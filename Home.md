# Talos PoC

- RPM naming convention

`<name>-<version>-<release>.<architecture>.rpm`

- Create a tar file out of RPMs

  tar --exclude="*dd2*" -cvf talos.tar *.rpm

- To query the files in an rpm

  rpm -ql package_name (#without .s390x extension)


- Install an rpm package

  rpm -ivh rpm_name

- Remove installed rpm package

  rpm -e rpm_name (#without .rpm extension)

- Read contents of an rpm file

  - Convert the rpm to cpio

  rpm2cpio package-file.rpm > package-file.cpio

  - Extract the contents

  mkdir temp-extract
  cd temp-extract
  cpio -id < ../package-file.cpio

- To check wrapping key in the image.img.gz
  tail -n 120 SWTestAppliance_DEVELOPMENT.img.gz | grep -ib wrap
  202068:    "wrapping_key_id": "DEVELOPMENT",