# -*- mode: ruby -*-
# vi: set ft=ruby :

MASTER_IP = "172.16.1.190"
POD_CIDR = "10.244.0.0/16"
SERVICE_CIDR = "10.96.0.0/12"
NODE_COUNT = 1

Vagrant.configure("2") do |config|
    config.vm.box = "ubuntu/jammy64"
    config.vm.box_check_update = false

   
    # Kubernetes Worker Nodes
    (1..NODE_COUNT).each do |i|
        config.vm.define "k8s-r-worker#{i}" do |worker|
            worker.vm.hostname = "k8s-r-worker#{i}"
            worker.vm.network "public_network", bridge: "Wireless LAN adapter Wireless Network Connection", ip: "172.16.1.#{i + 20}"

            worker.vm.provider "virtualbox" do |vb|
                vb.name = "k8s-r-worker#{i}"
                vb.memory = 4096
                vb.cpus = 2
                vb.gui = false
            end

            worker.vm.provision "shell", path: "scripts/common.sh"
            worker.vm.provision "shell", path: "scripts/worker.sh"
        end
    end
end
