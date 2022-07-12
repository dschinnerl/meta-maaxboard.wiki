Just some notes if someone is "finding" this... please keep in mind that I'm a total newbie regarging Yocto.

* Only for maaxboard, **not** for mini or nano. (So in the end all references to those two will be removed. Should be dedicated branch or so. I assume the "configuration selection", e.g. `SOME_ENV_VAR_maaxboardnano` doesn't work anymore or was a hack anyway.)
* Some "bb" syntax has changed. Yocto contains a script for fixing this. (e.g. scripts/contrib/convert-overrides.py)
* Regarding dhcpcd, https://docs.yoctoproject.org/3.2.3/ref-manual/migration-3.2.html#dhcp-server-client-replaced. I guess a newer version is in use so changing filename of recipe to dhcpcd_%.bbappend should work.
  * ./poky/documentation/migration-guides/release-notes-4.0.rst:- dhcpcd: upgrade 9.4.0 -> 9.4.1 => % should help
* The same applies to recipes-security/optee-imx/optee-os_3.10.0.imx.bbappend => %, different version, 5.10
* ~~I didn't test these changes yet (I disabled those recipes for now).~~ => Most changes have been validated. There may be some rough edges left.
* Qt5 needs to be replaced by Qt6, disabled/removed for now. IMHO, of course.
* `conf/local.conf.template`: `IMAGE_INSTALL:remove = "opencv"` (since it depends on Qt5)
* ~~u-boot needs to fixed to (2021 => 2022)~~ (u-boot-imx is still on 2021)
* ~~Not sure, but it seems dts aren't compiled. => so loading of "hdmi" and such doesn't work but it can be hacked... (`recipes-kernel/linux/linux-imx_5.15.bbappend`)~~ => `KERNEL_DTC_FLAGS = "-@"` required.
* `ATF_PLATFORM`, `IMX_BOOT_SOC_TARGET`
* https://www.mail-archive.com/openembedded-core@lists.openembedded.org/msg152274.html => `meta-maaxboard/images/lite-image.bb`

```
[dschinnerl@haw-wd1w meta-maaxboard]$ git diff images/lite-image.bb
diff --git a/images/lite-image.bb b/images/lite-image.bb
index fbca55e..fb715b7 100644
--- a/images/lite-image.bb
+++ b/images/lite-image.bb
@@ -66,5 +66,6 @@ CORE_IMAGE_EXTRA_INSTALL:append:maaxboardnano = "wifi-service"

 inherit extrausers
 EXTRA_USERS_PARAMS = "\
-    usermod -P avnet root; \
+    usermod -p jKUb0FXDxNPAw root; \
 "
+# avnet11
[dschinnerl@haw-wd1w meta-maaxboard]$
```

* https://github.com/Avnet/linux-imx/tree/maaxboard_5.10.35_2.0.0
  * Currently `sources/meta-imx/meta-bsp/recipes-kernel/linux/linux-imx_5.15.bb` and `linux-imx-headers_5.15.bb` modified. (=> Should be fixed at `recipes-kernel/linux/linux-maaxboard-src-5.10.inc`) -- verification pending.

```
SRCBRANCH = "maaxboard_5.10.35_2.0.0"
LOCALVERSION = ""
KERNEL_SRC ?= "https://github.com/Avnet/linux-imx;protocol=https;branch=${SRCBRANCH}"
KBRANCH = "${SRCBRANCH}"
SRC_URI = "${KERNEL_SRC}"
SRCREV = "81060a226b4e173a9ba7bc4c1379dc9efb7a035e"
```

```
[dietmar@imac5k meta-maaxboard] git status | grep -v .DS_Store
On branch kirkstone
Your branch is up to date with 'origin/kirkstone'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   conf/local.conf.sample
	deleted:    recipes-connectivity/dhcpcd/dhcpcd_9.4.0.bbappend
	deleted:    recipes-security/optee-imx/optee-os_3.10.0.imx.bbappend

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	recipes-connectivity/dhcpcd/dhcpcd_9.4.%.bbappend
	recipes-qt5/
	recipes-security/optee-imx/optee-os_%.imx.bbappend

no changes added to commit (use "git add" and/or "git commit -a")

---

gcc  -E -Wp,-MMD,arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.d.pre.tmp -nostdinc -I/home/dschinnerl/workspace/kirkstone/maaxboard/build/tmp/work-shared/maaxboard/kernel-source/scripts/dtc/include-prefixes -undef -D__DTS__ -x assembler-with-cpp -o arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.dts.tmp /home/dschinnerl/workspace/kirkstone/maaxboard/build/tmp/work-shared/maaxboard/kernel-source/arch/arm64/boot/dts/freescale/maaxboard-base.dts ; ./scripts/dtc/dtc -O dtb -o arch/arm64/boot/dts/freescale/maaxboard-base.dtb -b 0 -i/home/dschinnerl/workspace/kirkstone/maaxboard/build/tmp/work-shared/maaxboard/kernel-source/arch/arm64/boot/dts/freescale/ -i/home/dschinnerl/workspace/kirkstone/maaxboard/build/tmp/work-shared/maaxboard/kernel-source/scripts/dtc/include-prefixes -Wno-interrupt_provider -Wno-unit_address_vs_reg -Wno-unit_address_format -Wno-avoid_unnecessary_addr_size -Wno-alias_paths -Wno-graph_child_address -Wno-simple_bus_reg -Wno-unique_unit_address -Wno-pci_device_reg  -d arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.d.dtc.tmp arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.dts.tmp ; cat arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.d.pre.tmp arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.d.dtc.tmp > arch/arm64/boot/dts/freescale/.maaxboard-base.dtb.d


```