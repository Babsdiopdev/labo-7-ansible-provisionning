Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/xenial64" 
  config.vm.network "private_network", ip: "10.0.0.10"
  config.vm.provision "ansible_local" do |ansible|
    ansible.playbook = "nginx.yml"
    ansible.install = true
    ansible.install_mode = "pip"
    #.pip_install_cmd = "curl https://bootstrap.pypa.io/pip/3.5/get-pip.py | sudo python"
    #ansible.pip_install_cmd = "curl https://bootstrap.pypa.io/get-pip.py | sudo python"
    ansible.pip_install_cmd = "curl https://bootstrap.pypa.io/pip/2.7/get-pip.py | sudo python"
    end 

  end