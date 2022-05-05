Starting from within idc-isle-dc

```shell
git lfs install

cd ..

git clone https://github.com/jhu-idc/migration-file-server

cd migration-file-server

make

cd ../idc-isle-dc

make test
```