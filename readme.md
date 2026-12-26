# Fairwaves XTRX v5 on Raspberry Pi 5 / CM5 (with 52Pi Mini PCIe HAT M02)

Complete setup guide for running a legacy **Fairwaves XTRX v5** (`PCIe ID 10ee:7012`) on a **Raspberry Pi 5 or Compute Module 5 (CM5)** using a **52Pi Mini PCIe HAT M02** under Raspberry Pi OS (Linux 6.x ARM64).

## Platform Fixes Applied

| Component | Issue on Raspberry Pi 5 / CM5 | Solution Applied |
| :--- | :--- | :--- |
| **Memory Page Size** | Default 16 KB kernel pages (`kernel_2712.img`) break legacy XTRX DMA buffer allocation. | Switch to the 4 KB page size kernel (`kernel=kernel8.img`). |
| **32-Bit PCIe DMA** | BCM2712 maps system RAM at PCIe bus address `0x1000000000` (64 GB), while legacy XTRX FPGA DMA only supports 32-bit addresses. | Enable `dtoverlay=pcie-32bit-dma-pi5` so `bcm2712-iommu` maps 32-bit IOVAs. |
| **Single-BAR Gateware** | Fairwaves XTRX v5 (`10ee:7012`) exposes one 256 KB `BAR 0` instead of separate `BAR 0` and `BAR 1`. | Map `bar1_addr` to `bar0_addr + 0x10000` inside `xtrx.c`. |
| **Linux 6.x & IOMMU mmap** | Deprecated `class_create`/`pci_set_dma_mask`, removed `dma_to_phys`, and non-linear IOMMU `vmalloc` addresses break `remap_pfn_range`. | Update API calls and use `dma_mmap_coherent()` in `xtrxfd_mmap`. |
| **Module Load Timing** | Loading `xtrx.ko` via `/etc/modules-load.d/` runs before PCIe/IOMMU settles and can hang boot; `rmmod xtrx` causes a kernel panic. | Load `xtrx` via a post-boot `systemd` oneshot service after `multi-user.target`. |

## Step 1: Configure Boot, PCIe & 32-Bit DMA Overlay
Edit `/boot/firmware/config.txt` (`sudo nano /boot/firmware/config.txt`) and add under `[all]`:
```ini
kernel=kernel8.img
dtparam=pciex1
dtoverlay=pcie-32bit-dma-pi5
```
Reboot (`sudo reboot`), then verify:
```bash
getconf PAGESIZE       # Must output 4096
lspci -d 10ee:7012     # Must show Xilinx Corporation Device 7012
```

## Step 2: Build & Patch `xtrx_linux_pcie_drv`
```bash
sudo apt update
sudo apt install -y git build-essential cmake dkms linux-headers-\$(uname -r) python3

git clone https://github.com
cd xtrx_linux_pcie_drv

python3 -c '
with open("xtrx.c", "r") as f:
    src = f.read()

src = src.replace("#ifdef CONFIG_CPU_RK3399", "#if 1", 1)
src = src.replace("class_create(THIS_MODULE, DEVICE_NAME)", "class_create(DEVICE_NAME)", 1)
src = src.replace("pci_set_dma_mask(&pdev->dev, DMA_BIT_MASK(32))", "dma_set_mask_and_coherent(&pdev->dev, DMA_BIT_MASK(32))", 1)
src = src.replace("pci_set_consistent_dma_mask(&pdev->dev, DMA_BIT_MASK(32))", "0", 1)

old_mmap = """\t\tfor (i = 0, off = 0; i < BUFS; ++i, off += bufsize) {
#ifdef VA_DMA_ADDR_FIXUP
\t\t\tvoid *va = phys_to_virt(dma_to_phys(&xtrxdev->pdev->dev, pbufs[i].phys));
#else
\t\t\tvoid *va = pbufs[i].virt;
#endif
\t\t\tpfn = page_to_pfn(virt_to_page(va));

\t\t\tret = remap_pfn_range(vma, vma->vm_start + off,
\t\t\t\t\t\tpfn,
\t\t\t\t\t\tbufsize,
\t\t\t\t\t\tvma->vm_page_prot);
\t\t}"""

new_mmap = """\t\tfor (i = 0, off = 0; i < BUFS; ++i, off += bufsize) {
\t\t\tstruct vm_area_struct sub_vma = *vma;
\t\t\tsub_vma.vm_start = vma->vm_start + off;
\t\t\tsub_vma.vm_end = sub_vma.vm_start + bufsize;
\t\t\tsub_vma.vm_pgoff = 0;
\t\t\tret = dma_mmap_coherent(&xtrxdev->pdev->dev, &sub_vma,
\t\t\t\t\t\tpbufs[i].virt, pbufs[i].phys, bufsize);
\t\t\tif (ret)
\t\t\t\tbreak;
\t\t}"""

assert old_mmap in src
src = src.replace(old_mmap, new_mmap, 1)

old_map = """\tbar0_addr = pci_iomap(pdev, 0,  1 << 12);
\tif (!bar0_addr) {
\t\tdev_err(&pdev->dev, "Failed to map BAR 0.\\n");
\t\tgoto err_free_res;
\t}

\tbar1_addr = pci_iomap(pdev, 1,  1 << 16);
\tif (!bar1_addr) {
\t\tdev_err(&pdev->dev, "Failed to map BAR 1.\\n");
\t\tgoto err_unmap0;
\t}"""

new_map = """\tbar0_addr = pci_iomap(pdev, 0,  1 << 18);
\tif (!bar0_addr) {
\t\tdev_err(&pdev->dev, "Failed to map BAR 0.\\n");
\t\tgoto err_free_res;
\t}

\tbar1_addr = pci_iomap(pdev, 1,  1 << 16);
\tif (!bar1_addr) {
\t\tdev_info(&pdev->dev, "Single-BAR gateware detected; mapping BAR 1 at BAR 0 + 0x10000\\n");
\t\tbar1_addr = (char __iomem *)bar0_addr + 0x10000;
\t}"""

assert old_map in src
src = src.replace(old_map, new_map, 1)
src = src.replace("\tpci_iounmap(pdev, bar1_addr);", "\tif (pci_resource_len(pdev, 1)) pci_iounmap(pdev, bar1_addr);")
src = src.replace("\tpci_iounmap(pdev, xtrxdev->bar1_addr);", "\tif (pci_resource_len(pdev, 1)) pci_iounmap(pdev, xtrxdev->bar1_addr);")

with open("xtrx.c", "w") as f:
    f.write(src)
'

make
sudo cp 50-xtrx.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo make -C /lib/modules/(uname -r)/build M=(pwd) modules_install
sudo depmod -a
```

## Step 3: Safe Post-Boot Module Service
*(Warning: Do not use `/etc/modules-load.d/` and never run `rmmod xtrx` on Pi 5 / CM5.)*
```bash
sudo tee /etc/systemd/system/xtrx-load.service > /dev/null << 'EOF'
[Unit]
Description=Load XTRX PCIe Kernel Module after boot
After=multi-user.target systemd-udev-settle.service

[Service]
Type=oneshot
ExecStart=/sbin/modprobe xtrx
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now xtrx-load.service
ls -l /dev/xtrx*
```

## Step 4: Build Userspace Libraries (`libxtrx` & SoapySDR)
```bash
sudo apt install -y pkg-config python3-dev python3-numpy python3-cheetah swig libsoapysdr-dev soapysdr-tools

mkdir -p ~/xtrx_src && cd ~/xtrx_src
git clone https://github.com
mkdir -p liblms7002m/build && cd liblms7002m/build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local && make -j4 && sudo make install && sudo ldconfig

cd ~/xtrx_src
for repo in libxtrxll libxtrxdsp; do
    git clone https://github.com{repo}.git
    mkdir -p \({repo}/build && cd\){repo}/build
    cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local && make -j4 && sudo make install && sudo ldconfig
    cd ~/xtrx_src
done

git clone https://github.com
mkdir -p libxtrx/build && cd libxtrx/build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DENABLE_SOAPY=ON -DCMAKE_C_FLAGS="-I/usr/local/include"
make -j4 && sudo make install && sudo ldconfig
```

## Step 5: Verify
```bash
SoapySDRUtil --find="driver=xtrx"
/usr/local/lib/xtrx/test_xtrx -l
```
