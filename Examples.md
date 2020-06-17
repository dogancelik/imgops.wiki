Open up your command prompt:

## Upload a file

Reverse search a local file and open Google & TinEye results:

```batch
imgops search "C:\my_file.jpg" -t google,tineye
```

## Pass a URL

Reverse search a URL and open Google results:

```batch
imgops search "http://example.com/foobar.jpg" -t google
```

## Upload from Clipboard

This is Windows only.
[Check the file here](https://gist.github.com/dogancelik/221ea6a1683ea0541d55cc59b9d69a54) and
[download here](https://gist.github.com/dogancelik/221ea6a1683ea0541d55cc59b9d69a54/archive/b35f4880be8532bd22108d23c6c808fc401b3d04.zip)

## Other flags

* Select a target from list: `-s`
* Output search URL: `-r`