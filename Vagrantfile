Vagrant.configure("2") do |config|
  config.vm.box = "debian/jessie64"

  # Common provisioning for all nodes
  config.vm.provision "shell", inline: <<-SHELL
    apt update
    apt install -y \
      curl \
      wget \
      vim \
      net-tools \
      iputils-ping \
      ca-certificates \
      gnupg \
      lsb-release
  SHELL

  nodes = [
    { name: "node1", ip: "192.168.56.11", data: "node1-data" },
    { name: "node2", ip: "192.168.56.12", data: "node2-data" },
    { name: "node3", ip: "192.168.56.13", data: "node3-data" }
  ]

  nodes.each do |node|
    config.vm.define node[:name] do |n|
      n.vm.hostname = node[:name]

      # Private network (cluster communication)
      n.vm.network "private_network", ip: node[:ip]

      # Shared cluster-wide data
      n.vm.synced_folder "./shared-data", "/cluster/shared"

      # Node-specific persistent data
      n.vm.synced_folder "./#{node[:data]}", "/cluster/data"

      # libvirt provider settings
      n.vm.provider :libvirt do |lv|
        lv.memory = 2048
        lv.cpus = 2
        lv.nested = true
      end

      # Node-specific provisioning
      n.vm.provision "shell", inline: <<-SHELL
        echo "#{node[:name]} ready"
      SHELL
    end
  end
end
