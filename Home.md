Just some notes if someone is "finding" this...

* Some "bb" syntax has changed. Yocto contains a script for fixing this. (e.g. scripts/contrib/convert-overrides.py)
* Regarding dhcpcd, https://docs.yoctoproject.org/3.2.3/ref-manual/migration-3.2.html#dhcp-server-client-replaced. I guess a newer version is in use so changing filename of recipe to dhcpcd_%.bbappend should work.
** ./poky/documentation/migration-guides/release-notes-4.0.rst:- dhcpcd: upgrade 9.4.0 -> 9.4.1 => % should help
* The same applies to recipes-security/optee-imx/optee-os_3.10.0.imx.bbappend => %, different version, 5.10
* I didn't test these changes yet (I disabled those recipes for now).
* Qt5 needs to be replaced by Qt6, disabled/removed for now. IMHO, of course.
