Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"

  # Common provisioning for all Cloud-1 machines
  config.vm.provision "file",
    source: "~/.ssh/cloud1.pub",
    destination: "/tmp/cloud1.pub"

  config.vm.provision "shell", inline: <<-SHELL
    set -e

    apt-get update
    apt-get install -y python3 openssh-server

    if ! id ubuntu >/dev/null 2>&1; then
      adduser --disabled-password --gecos "" ubuntu
    fi

    usermod -aG sudo ubuntu

    install -d -m 700 -o ubuntu -g ubuntu /home/ubuntu/.ssh

    install -m 600 -o ubuntu -g ubuntu \
      /tmp/cloud1.pub \
      /home/ubuntu/.ssh/authorized_keys

    # Allow Ansible to use sudo without an interactive password
    echo "ubuntu ALL=(ALL:ALL) NOPASSWD: ALL" \
      > /etc/sudoers.d/ubuntu

    chmod 440 /etc/sudoers.d/ubuntu
  SHELL

  machines = {
    "ymafaman-a" => "192.168.56.10",
    "ymafaman-b" => "192.168.56.11"
  }

  machines.each do |name, ip|
    config.vm.define name do |machine|
      machine.vm.hostname = name
      machine.vm.network "private_network", ip: ip

      machine.vm.provider "virtualbox" do |vb|
        vb.name = name
        vb.memory = 1024
        vb.cpus = 1
      end
    end
  end
end