# Q4OS Plasma Desktop

A metapackage: it installs the Plasma desktop with the Q4OS tools, and adjusts a few defaults.

## Building

On Q4OS, in this folder:

```
sudo apt install build-essential
sudo apt build-dep ./
dpkg-buildpackage -b -uc -us
```

The package is created in the parent folder.

For Quarkos, the Ubuntu based edition, replace the files in `debian/` by their `.ubu` variants first, for example `control` by `control.ubu`.

## License

GNU GPL version 3 with additional terms, see [NOTICE](NOTICE) and [LICENSE](LICENSE).
