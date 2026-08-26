\# Installation Diagram – HP Pavilion Ubuntu Setup



\## Migration Overview



┌─────────────────────────────────────────────────────────────────┐

│ HP Pavilion 15 (K7P99EA#ABU) │

│ │

│ ┌─────────────────────┐ ┌─────────────────────────┐ │

│ │ Before │ │ After │ │

│ │ │ │ │ │

│ │ Windows 10 │────────▶│ Ubuntu 26.04 LTS │ │

│ │ │ erased │ "Resolute Raccoon" │ │

│ │ WDC WD10JPVX │ │ │ │

│ │ \~1 TB HDD │ │ WDC WD10JPVX │ │

│ │ │ │ \~1 TB HDD │ │

│ └─────────────────────┘ └─────────────────────────┘ │

└─────────────────────────────────────────────────────────────────┘



Installation Process



┌─────────────────────┐

│ USB Drive 128 GB │

│ │

│ Ubuntu 26.04 LTS │

│ ISO (5.9 GB) │

│ │

│ Created with: │

│ Rufus 4.15 │

└──────────┬──────────┘

│

│ Boot via F9

│ UEFI (non CSM)

▼

┌─────────────────────────────────────────────────────────────────┐

│ HP Pavilion 15 │

│ │

│ CPU: Intel Core i3-5157U @ 2.50GHz │

│ RAM: 8 GB DDR3 1600 MT/s │

│ Disk: WDC WD10JPVX \~1 TB HDD │

│ Boot: UEFI │

│ │

│ BIOS change required: │

│ Legacy Support: Enabled → Disabled │

└─────────────────────────────────────────────────────────────────┘



Post-Installation



┌─────────────────────────────────────────────────────────────────┐

│ Ubuntu 26.04 LTS – Resolute Raccoon │

│ │

│ User: fifthace │

│ Hostname: ubuntu │

│ │

│ $ sudo apt update \&\& sudo apt upgrade -y │

│ 140 packages upgraded │

│ │

│ Status: ✅ Fully updated and ready to use │

└─────────────────────────────────────────────────────────────────┘

