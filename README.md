# Workstation PC

## Table of Contents
1. [Part List](#part-list)
2. [Motherboard Layout](#motherboard-layout)
3. [Case Fan Layout](#Case-fan-layout)
4. [Power Supply Connector Layout](#power-supply-connector-layout)
5. [Build Photos](#build-photos)
    1. [Motherboard](#motherboard)
    2. [Test Bench](#test-bench)
    3. [Case](#case)
7. [Videos](#videos)

## Part List

View on [Amazon.com](https://www.amazon.com/hz/wishlist/ls/2VGFDNAYOAE9Z?viewType=list)

| Image | Manufacturer | Product | Function | QTY | Links |
|---|---|---|---|---|---|
| ![image](https://user-images.githubusercontent.com/41975478/228749807-730def05-ac82-4259-978c-2526a7cdc52f.png) | AMD | [Ryzen 9 7950X3D](https://www.amd.com/en/product/12741) | CPU | 1 |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749766-53dd1cdf-c7e1-4476-990c-760fa64e506f.png) | MSI / NVIDIA | [GeForce RTX 4090 24GB](https://www.msi.com/Graphics-Card/GeForce-RTX-4090-SUPRIM-X-24G) | Graphics Card | 1 |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749741-3452b18d-c349-4582-90fa-ea430b4bb28c.png) | ASUS | [ProArt X670E-Creator WiFi](https://www.asus.com/motherboards-components/motherboards/proart/proart-x670e-creator-wifi/) | Motherboard | 1 | •[Manual PDF](https://dlcdnets.asus.com/pub/ASUS/mb/Socket%20AM5/ProArt%20X670E-CREATOR%20WIFI/E21293_ProArt_X670E-CREATOR_WIFI_UM_V2_WEB.pdf?model=ProArt%20X670E-CREATOR%20WIFI)<br>•[BIOS Manual PDF](https://dlcdnets.asus.com/pub/ASUS/mb/13MANUAL/PRIME_PROART_TUF_GAMING_AMD_AM5_Series_BIOS_EM_WEB_EN.pdf?model=ProArt%20X670E-CREATOR%20WIFI) |
| ![image](https://user-images.githubusercontent.com/41975478/228749702-56e5bf88-18da-474c-9f86-1f1b0814810f.png) | Lian Li | [LANCOOL II MESH C Performance](https://lian-li.com/product/lancool-ii-mesh/) | Case | 1 | [Manual PDF](https://pixelday.github.io/workstation-pc/assets/Lian_Li_LANCOOL_II_Mesh_Performance_C_Manual.pdf) |
| ![image](https://user-images.githubusercontent.com/41975478/228749659-cf4a9c74-724d-46a6-8bca-cb13ccd2baef.png) | Corsair | [RM1200x Shift](https://www.corsair.com/us/en/Categories/Products/Power-Supply-Units/RMx-SHIFT-Series-Fully-Modular-Power-Supplies/p/CP-9020254-NA) | Power Supply | 1 | [Manual PDF](https://pixelday.github.io/workstation-pc/assets/Corsair_RM1200x_Shift_Manual_en.pdf) |
| ![image](https://github.com/user-attachments/assets/1d8ccfa7-e95d-4ee2-b8e9-6d3789131146) | Kingston Technology | [128GB (2x64GB) DDR5 5600MT/s CL36 FURY Beast Black EXPO](https://www.kingston.com/en/memory/gaming/kingston-fury-beast-ddr5-memory?speed=5600mt%2Fs&total%20(kit)%20capacity=128gb&kit=kit%20of%202&cas%20latency=36&dram%20density=32gbit&profile%20type=amd%20expo%20%2F%20intel%20xmp&color=black) | Memory | 1<br>(kit includes 2 sticks) | [Spec sheet PDF](https://www.kingston.com/datasheets/KF556C36BBEK2-128.pdf) |
| ![image](https://user-images.githubusercontent.com/41975478/228749588-e7c4ad23-d5a6-4b8a-9ad2-18fc43ba71d3.png) | Samsung | [980 PRO 2TB NVMe PCIe Gen4 M.2](https://www.samsung.com/us/computing/memory-storage/solid-state-drives/980-pro-pcie-4-0-nvme-ssd-2tb-mz-v8p2t0b-am/) | SSD Storage for OS boot | 2<br>(1 for Windows boot, 1 for Linux boot) |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749551-0504556c-fb51-4fd4-b329-2052d374c11c.png) | Western Digital | [WD_BLACK 4TB SN850X NVMe PCIe Gen4 M.2](https://www.westerndigital.com/products/internal-drives/wd-black-sn850x-nvme-ssd#WDS400T2X0E) | SSD Storage for data | 1 |  |
| ![image](https://user-images.githubusercontent.com/41975478/228748609-8139ccc7-03eb-4d2c-a9fd-f0f0ce455aac.png) | Noctua | [NH-D15S chromax.Black](https://noctua.at/en/nh-d15s-chromax-black) | CPU Cooler | 1 |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749375-f744601b-27ab-4be7-b58a-0db7b6c641f2.png) | Noctua | [NF-A12x25 PWM chromax.Black.swap 120mm](https://noctua.at/en/nf-a12x25-pwm-chromax-black-swap) | Aux Fan for CPU Cooler | 1 |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749406-1c434329-701e-4c39-bdfb-948c260941b5.png) | Noctua | [NF-A14 PWM chromax.Black.swap 140mm](https://noctua.at/en/nf-a14-pwm-chromax-black-swap) | Case Fan | 3<br>(front-top intake, front-middle intake, top-rear exhaust |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749425-f7e1b58a-1701-448b-83f7-a175847080d9.png) | Noctua | [NF-F12 PWM chromax.Black.swap 120mm](https://noctua.at/en/nf-f12-pwm-chromax-black-swap) | Case Fan | 4<br>(front-bottom intake, bottom-front intake, bottom-rear intake, rear exhaust) |  |
| ![image](https://user-images.githubusercontent.com/41975478/228748748-d5aed7c4-ed1a-4ec2-adaa-43b0dbfe3c81.png) | Thermalright | [ASF-Black AM5 CPU Holder](http://www.thermalright.com/product/am5-secure-frame-black/) | Anti-Bending Contact Frame | 1 |  |
| ![image](https://user-images.githubusercontent.com/41975478/228749220-1e1b0f01-05ba-47bd-a600-cb1cb043d557.png) | PANO-MOUNTS | Graphics Card GPU Brace | Anti-Sag Stand | 1 |  |
| ![image](https://user-images.githubusercontent.com/8367927/229331751-7004bfd1-40ec-4249-8ede-cd298f52d511.png) | Prolimatech | [Pk-3 Nano Aluminum - 5g](http://www.prolimatech.com/en/products/detail.asp?id=1582) | Thermal Compound | 1 |  |

## Motherboard Layout

![image](https://user-images.githubusercontent.com/8367927/229332392-85706731-1216-4a27-91d4-cb8ffbde5d14.png)

![image](https://user-images.githubusercontent.com/8367927/229332341-eea5c472-77d5-43a4-bae7-9db30175c7d4.png)

## Case Fan Layout

[![image](https://user-images.githubusercontent.com/8367927/229331914-ca430e26-f829-45a1-ad68-a02a7d59835f.png)](https://pixelday.github.io/workstation-pc/assets/case-fan-chart.pdf)

## Power Supply Connector Layout

![image](https://user-images.githubusercontent.com/8367927/229332368-07e1058d-18f9-47af-bb10-f5a6eafea882.png)

## Build Photos

Note that the photos show the original Corsair Vengeance DDR5 64GB (2x32GB) 5600MHz C40 EXPO memory which has since been upgraded to Kingston 128GB (2x64GB) DDR5 5600MT/s CL36 FURY Beast EXPO.

![image](https://user-images.githubusercontent.com/8367927/229332731-723fce09-5557-4f29-9068-f0812da622f1.png)

### Motherboard
![image](https://user-images.githubusercontent.com/8367927/229332753-ad58d810-53e5-48a7-a6f5-5e9558efbdcf.png)
![image](https://user-images.githubusercontent.com/8367927/229332768-406a2c22-6d3b-4a2e-9c55-b9bb4903793b.png)
![image](https://user-images.githubusercontent.com/8367927/229332786-6c484a69-f8aa-40d0-8e76-f657babd8f75.png)
![image](https://user-images.githubusercontent.com/8367927/229332795-4b63207d-e954-446f-84c8-fb841a801a8c.png)
![image](https://user-images.githubusercontent.com/8367927/229332804-a1507bad-d20c-4941-8834-cdbf7d663e6f.png)
![image](https://user-images.githubusercontent.com/8367927/229332816-bc281932-39c6-41f8-b8b2-9db6df114ba3.png)
![image](https://user-images.githubusercontent.com/8367927/229332849-2b6dbdb2-02fe-48e7-a07c-436c30a39b43.png)

### Test Bench
![image](https://user-images.githubusercontent.com/8367927/229332858-6e320bbe-66ed-487b-8533-1cb210c1bcb4.png)
![image](https://user-images.githubusercontent.com/8367927/229332870-32f8718e-bdc4-46ae-9619-a23d08fb557f.png)
![image](https://user-images.githubusercontent.com/8367927/229332885-425e6f29-c970-41d2-99cd-8a1c511e781a.png)
![image](https://user-images.githubusercontent.com/8367927/229332895-b363de6b-de84-4f0c-8427-8b3585bda0e1.png)
![image](https://user-images.githubusercontent.com/8367927/229332903-0b145744-a586-4f92-a5f7-331e052004b6.png)

### Case
![image](https://user-images.githubusercontent.com/8367927/229332914-41a188b1-7bef-4c57-b955-ea499254dba8.png)
![image](https://user-images.githubusercontent.com/8367927/229332919-8ed49700-e28b-4963-9d90-cc367c411b13.png)
![image](https://user-images.githubusercontent.com/8367927/229332923-3615cf5b-72dd-4f42-bb69-39f9eb02720b.png)
![image](https://user-images.githubusercontent.com/8367927/229332928-dff14350-31a0-43d6-8af2-400f8bb5d7e3.png)
![image](https://user-images.githubusercontent.com/8367927/229333264-19cfd1c2-66f2-4a3b-8be3-2df47894b511.png)
![image](https://user-images.githubusercontent.com/8367927/229333256-6e21cb79-b9f6-4b76-b97d-ae44dd1ac339.png)
![image](https://user-images.githubusercontent.com/8367927/229333245-1affd266-77b0-4a43-838a-62f6d3df7ea2.png)
![image](https://user-images.githubusercontent.com/8367927/229332936-36e4c752-2038-40bb-9536-3b9d32657233.png)
![image](https://user-images.githubusercontent.com/8367927/229332943-00583a18-1b8c-41a1-b27d-f65f34c7de64.png)
![image](https://user-images.githubusercontent.com/8367927/229332950-bd2f12d2-d6cf-4703-acda-c3c48bf20d06.png)

## Videos

- [How to Build a PC - Step by Step Beginners Guide on YouTube](https://youtu.be/cMSj8DgnmaQ?list=PLPAaRfOkZNZ-o_Kw3NmcOVgbPVNVt_m6l)
- [Cable Management](https://pixelday.github.io/workstation-pc/assets/case-management.mov)
- [Interior Reveal](https://pixelday.github.io/workstation-pc/assets/interior-reveal.mov)
