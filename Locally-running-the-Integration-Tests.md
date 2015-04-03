The docker image itself is private, because it contains a virtual
image of Windows XP. If you are planning on contributing to FreeSlick,
send a request **with your Docker Hub username** to [`fommil`](https://github.com/fommil) to get access, and install [virtualbox](https://www.virtualbox.org/). You can also [build your own freeslick docker image](https://github.com/fommil/freeslick/tree/docker-base).

When granted permissions, login to docker hub and download the FreeSlick docker image:

```bash
docker login # answer security questions when prompted
docker pull fommil/freeslick
```

Unfortunately, due to incompatibilities between host/guest OS, the
MSSQL must be run on the host machine instead of inside docker. To
install MSSQL, obtain the virtualbox image from the docker image,
in one shell type

```bash
docker run -it --rm fommil/freeslick
```

and then in another use `mount | grep aufs` to find where that
container is mounted e.g.
`CONTAINER=/var/lib/docker/aufs/mnt/524cc2ef91aca485206e6a62332072ef233decbb2ba21978badf3b4b3b45752c`.
Then copy and import the virtualbox files:

```bash
mkdir /tmp/mssql
for A in MSSQL-disk1.vmdk  MSSQL.ovf pcbios.bin ; do
  sudo cp -v $CONTAINER/tmp/mssql/$A /tmp/mssql/
done

sudo cp /tmp/mssql/pcbios.bin /usr/share/virtualbox/pcbios.bin
VBoxManage import /tmp/mssql/MSSQL.ovf
VBoxManage setextradata MSSQL VBoxInternal/Devices/pcbios/0/Config/BiosRom /usr/share/virtualbox/pcbios.bin
```

and you should be able to start MSSQL by starting the virtual machine

```bash
VBoxManage startvm --type headless MSSQL
```

To run the tests, bring up the MSSQL virtual image and then `sbt it:test` should work!

You can also use docker to test arbitrary branches of freeslick (this is useful when reviewing Pull Requests), e.g. to test `fommil`'s `master` branch, type:

```bash
docker run -it --rm --net host fommil/freeslick /root/ci.sh fommil master
```

Shut down MSSQL with

```bash
VBoxManage controlvm MSSQL acpipowerbutton
```
