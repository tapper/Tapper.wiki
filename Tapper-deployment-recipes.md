## Create a clientpkg

A client pkg is built by creating a chroot, installing Tapper libraries in /opt/tapper
and creating a .tar.gz package from it. You can use Tapper-Deployment for this:

```bash
git clone git://github.com/tapper/Tapper-Deployment.git
cd Tapper-Deployment/installer/
sudo make clientpkgs
```
