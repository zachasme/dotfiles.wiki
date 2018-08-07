* Install Arch Linux
* Install display manager: bspwm
* Install hotkey daemon: sxhkd
* Install terminal: termite

### Tools

* redshift

### SSH
#### ```~/.ssh/config```
```
# Remeber keys
Host *
	AddKeysToAgent yes
Host 213.133.110.138
	ForwardAgent yes
Host 35.158.93.72
	ForwardAgent yes
```


### Integrated gfx

* Do not install any video driver, use modesetting

### Best practice python package management

* Install systemwide using pacman (becuase som packages will inevitably depend on a python-* package)
* Use pipenv for projects