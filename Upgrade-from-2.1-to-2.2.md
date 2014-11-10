In order to upgrade from Codebrag 2.1 to 2.2 you need to:

1. [Download and unpack new package](#step-1-download-and-unpack)
2. [Copy `data` and `repos` directores and your `codebrag.conf` file](#step-2-copy-data-and-repos-directories-and-your-codebragconf-file)
3. [Run upgrade script](#step-3-run-upgrade-script)

**Ping us at ask@codebrag.com** if you encounter any issues with the upgrade process. We will do our best to help you.

**Note:** Commands bellow assume you are on Linux.

## Step 1. Download and unpack
Download the new package, unpack (keep the old installation):
```
wget https://s3-eu-west-1.amazonaws.com/codebrag-dist/v2.2/codebrag-2.2.zip
unzip codebrag.zip
```
That should create directory `codebrag-2.2`.

## Step 2. Copy 'data' and 'repos' directories and your codebrag.conf file

Stop the old Codebrag:
```
cd <old codebrag>
./codebrag.sh stop
```

and copy contents of data and repos directories and your codebrag.conf file to new Codebrag location:
```
cp -r <old codebrag>/data <old codebrag>/repos codebrag-2.2
cp <old codebrag>/codebrag.conf codebrag-2.2
```

repos directory should now contain clone of your repository. Please, do not clone additional repositories yet.

## Step 3. Run upgrade script

Run upgrade script from new Codebrag:
```
cd ../codebrag-2.2
./upgrade_21_22.sh
```

Finally, start Codebrag with:
```
./codebrag.sh start
```