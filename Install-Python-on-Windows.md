## Install Python

Head over to:
- https://www.python.org/downloads/windows/

Im using:
- https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe

Use the installation wizard and ensure that you append the PATH variable:

![image](https://user-images.githubusercontent.com/567298/153745282-694035ae-cb33-4336-86da-87c9558506d5.png)

Then ensure python is installed by running `python` in a terminal:

![image](https://user-images.githubusercontent.com/567298/153745356-b47fc403-e3bb-4cfc-ab70-a7e29ec0ee0c.png)


## Chocolatey

If you want to use `choco`, you can install [chocolatey](https://docs.chocolatey.org/) using powershell:

```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

The package instructions for python can be found here:

- https://community.chocolatey.org/packages/python3#install

For more instructions see:

- https://docs.chocolatey.org/en-us/choco/setup#installing-chocolatey
