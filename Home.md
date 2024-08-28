# Talos PoC

## Create a tar file out of RPMs

tar --exclude="*dd2*" -cvf talos.tar *.rpm

## To query the files in an rpm

rpm -ql <package name> (#without .s390x extension)


## Install an rpm package

rpm -ivh <rpm name>