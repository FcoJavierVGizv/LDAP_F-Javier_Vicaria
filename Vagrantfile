Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.javier.test"
    dns.vm.network "private_network", ip: "192.168.57.5"
    dns.vm.provision "shell", inline: "apt-get update"
  end

  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.javier.test"
    negocio.vm.network "private_network", ip: "192.168.57.7"
    negocio.vm.provision "shell", inline: "apt-get update && apt-get install -y apache2 curl"
  end

  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap.javier.test"
    ldap.vm.network "private_network", ip: "192.168.57.8"
    ldap.vm.provision "shell", inline: "apt-get update"
  end
end