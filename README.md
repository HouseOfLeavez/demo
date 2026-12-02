sudo apt update
sudo apt install -y build-essential bzip2
cd /media/$USER/VBox*
sudo ./VBoxLinuxAdditions.run

sudo mkdir -p /mnt/cdrom
sudo mount /dev/cdrom /mnt/cdrom
cd /mnt/cdrom
sudo ./VBoxLinuxAdditions.run
