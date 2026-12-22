# -*- mode: ruby -*-
# vi: set ft=ruby :

# Shell helpers for the CentOS provisioners. Repository release RPMs are not
# installed from URLs: a signing key is fetched over HTTPS, gpg exports only the
# pinned full fingerprint from the download, that export is imported only if it
# holds exactly that one key, and the repository is defined locally with
# gpgcheck=1.
SIGNED_REPO_HELPERS = <<-'SH'
      CLOUDERA_KEY=F36A89E33CC1BD0F71079007327574EE02A818DD
      MESOSPHERE_KEY=81026D0004C44CF7EF55ADF8DF7D54CBE56151BF
      import_key() {
        k=$(mktemp -d) &&
        mkdir -m 700 "$k/all" "$k/one" &&
        curl -fsS -o "$k/download" "https://keyserver.ubuntu.com/pks/lookup?op=get&options=mr&search=0x$1" &&
        gpg --batch --homedir "$k/all" --import "$k/download" &&
        gpg --batch --homedir "$k/all" --armor --export-options export-minimal --export "$1" > "$k/key.asc" &&
        gpg --batch --homedir "$k/one" --import "$k/key.asc" &&
        [ "$(gpg --batch --homedir "$k/one" --with-colons --fixed-list-mode --with-fingerprint --list-keys |
          awk -F: '{ if (p && $1 == "fpr") f = $10; p = 0 } $1 == "pub" { n++; p = 1 } END { if (n == 1) print f }')" = "$1" ] &&
        rpm --import "$k/key.asc" || { echo "signing key $1 failed verification" >&2; exit 1; }
      }
      # signed_repo FILE ID BASEURL [ID BASEURL ...]
      signed_repo() {
        f="/etc/yum.repos.d/$1.repo"; shift; : > "$f"
        while [ $# -gt 1 ]; do
          printf '[%s]\nname=%s\nbaseurl=%s\nenabled=1\ngpgcheck=1\n\n' "$1" "$1" "$2" >> "$f"; shift 2
        done
      }
SH

Vagrant.configure("2") do |config|
  config.ssh.forward_agent = true
  config.vm.synced_folder Dir.getwd, "/home/vagrant/roles/ansible-marathon", nfs: true

  # give Virtualbox more mem for Java to build
  config.vm.provider :virtualbox do |vb|
    vb.customize ["modifyvm", :id, "--memory", "2048"]
  end

  config.vm.define 'ubuntu', primary: true do |c|
    c.vm.network "private_network", ip: "192.168.100.2"
    c.vm.box = "mesos-0.20.0_ubuntu-14.04_amd64_virtualbox_0.20.0.3"
    c.vm.box_url = "https://s3-us-west-1.amazonaws.com/everpeace-vagrant-mesos/mesos-0.20.0_ubuntu-14.04_amd64_virtualbox_0.20.0.3.box"

    c.vm.provision "shell" do |s|
      s.inline = "apt-get update -y; apt-get install python-dev python-pip -y; pip install -U ansible; service mesos-master restart"
      s.privileged = true
    end

    c.vm.provision "ansible" do |ansible|
      ansible.playbook = "tests/playbook.yml"
    end

  end

  # centos:
  config.vm.define 'centos' do |c|
    c.vm.network "private_network", ip: "192.168.100.3"
    c.vm.box = "centos65-x86_64-20140116"
    c.vm.box_url = "https://github.com/2creatives/vagrant-centos/releases/download/v6.5.3/centos65-x86_64-20140116.box"

    c.vm.provision "shell" do |s|
      s.inline = "#{SIGNED_REPO_HELPERS}
      hostname localhost;
      iptables -F;
      service iptables save;
      import_key $CLOUDERA_KEY;
      signed_repo cloudera-cdh4 cloudera-cdh4 'http://archive.cloudera.com/cdh4/redhat/6/x86_64/cdh/4/';
      yum -y install zookeeper;
      zookeeper-server-initialize --myid=1
      zookeeper-server start;
      import_key $MESOSPHERE_KEY;
      signed_repo mesosphere mesosphere 'http://repos.mesosphere.com/el/6/$basearch/' mesosphere-noarch 'http://repos.mesosphere.com/el/6/noarch/';
      yum -y install mesos;
      #mesos-init-wrapper master &;
      "
      s.privileged = true
    end

    c.vm.provision "ansible" do |ansible|
      ansible.playbook = "tests/playbook.yml"
    end
  end

  # centos 7:
  config.vm.define 'centos7' do |c|
    c.vm.network "private_network", ip: "192.168.100.4"
    c.vm.box = "centos/7"
    c.vm.provision "shell" do |s|
      s.inline = "#{SIGNED_REPO_HELPERS}
      hostname localhost;
      iptables -F;
      service iptables save;
      import_key $CLOUDERA_KEY;
      signed_repo cloudera-cdh4 cloudera-cdh4 'http://archive.cloudera.com/cdh4/redhat/6/x86_64/cdh/4/';
      yum -y install zookeeper;
      zookeeper-server-initialize --myid=1
      zookeeper-server start;
      import_key $MESOSPHERE_KEY;
      signed_repo mesosphere mesosphere 'http://repos.mesosphere.com/el/7/$basearch/' mesosphere-noarch 'http://repos.mesosphere.com/el/7/noarch/';
      yum install -y epel-release;
      yum -y install mesos ansible;
      "
      s.privileged = true
    end
  end
  
end