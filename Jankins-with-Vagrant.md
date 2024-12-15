Want to learn a bit more about both Jenkins and Vagrant.  So I'll spin up a Vagrant box and do the experimentation there. 


Start with fresh Vagrantfile: `vagrant init ubuntu/jammy64`, `vagrant up`, `vagrant ssh`.  Note, I have not found a Canonical or Hashicorp noble box, so I'll stick with 22.04 (jammy) for now.

`vagrant up` froze at something along the lines of the ssh key method.  It turns out it just took a long time to boot.  Brought up the virtual box GUI, and could watch the boot process.

Pasting into a Powershell terminal doesn't work the same way as with PuTTY.  When I paste a multi-line thing, the shell only executes the first one, and throws away the rest.  I don't know if I'm doing something wrong or it is a setting. Annoying.

Do what is needed to get Jenkins running.  
Installing openjdk-21-jre takes a LONG time.  Should build a box with Packer to make this fast.
```
sudo apt install fontconfig openjdk-21-jre -y
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```

