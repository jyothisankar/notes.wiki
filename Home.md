# Talos PoC

## Create a tar file out of RPMs

tar --exclude="*dd2*" -cvf talos.tar *.rpm

## To query the files in an rpm

rpm -ql <package name> (#without .s390x extension)


## Install an rpm package

rpm -ivh <rpm name>

## Remove installed rpm package

rpm -e <rpm name> (#without .rpm extension)

## Read contents of an rpm file

### Convert the rpm to cpio

rpm2cpio package-file.rpm > package-file.cpio

### Extract the contents

mkdir temp-extract
cd temp-extract
cpio -id < ../package-file.cpio
