pkgbase=jappeos_system_config
pkgname=(
    'jappeos_system_config'
    'jappeos_system_config_live'
)

pkgver=1.0.1
pkgrel=1
pkgdesc="JappeOS system configuration"
arch=('any')
url="https://github.com/JappeOS/$pkgbase"
license=('AGPL-3.0-or-later')

package_jappeos_system_config() {
    pkgdesc="Default JappeOS system configuration"

    depends=(
        'systemd'
        'pacman'
    )

    backup=('etc/sudoers.d/20-jappeos-wheel')

    install -Dm644 \
        "$startdir/config/libalpm/hooks/20-jappeos-systemd-presets.hook" \
        "$pkgdir/usr/share/libalpm/hooks/20-jappeos-systemd-presets.hook"

    install -Dm755 \
        "$startdir/config/scripts/apply-systemd-presets" \
        "$pkgdir/usr/lib/jappeos/apply-systemd-presets"

    install -d "$pkgdir/usr/lib/modprobe.d"
    cp -R --no-preserve=ownership "$startdir/config/modprobe.d/." \
        "$pkgdir/usr/lib/modprobe.d/"

    install -d "$pkgdir/usr/lib/motd.d"
    cp -R --no-preserve=ownership "$startdir/config/motd.d/." \
        "$pkgdir/usr/lib/motd.d/"
    
    install -d "$pkgdir/usr/lib/NetworkManager"
    cp -R --no-preserve=ownership "$startdir/config/NetworkManager/." \
        "$pkgdir/usr/lib/NetworkManager/"

    install -d "$pkgdir/usr/lib/pacman.d"
    cp -R --no-preserve=ownership "$startdir/config/pacman.d/." \
        "$pkgdir/usr/lib/pacman.d/"

    install -d "$pkgdir/etc/ssh"
    cp -R --no-preserve=ownership "$startdir/config/ssh/." \
        "$pkgdir/etc/ssh/"

    #install -d "$pkgdir/etc/sudoers.d"
    #cp -R --no-preserve=ownership "$startdir/config/sudoers.d/." \
    #    "$pkgdir/etc/sudoers.d/"

    install -Dm440 "$startdir/config/sudoers.d/20-jappeos-wheel" \
        "$pkgdir/etc/sudoers.d/20-jappeos-wheel"

    install -d "$pkgdir/usr/lib/systemd"
    cp -R --no-preserve=ownership "$startdir/config/systemd/." \
        "$pkgdir/usr/lib/systemd/"

    install -Dm644 \
        "$startdir/config/issue.net" \
        "$pkgdir/usr/share/jappeos/issue.net"
}

package_jappeos_system_config_live() {
    pkgdesc="Default JappeOS live-system configuration"

    depends=(
        "jappeos_system_config=$pkgver-$pkgrel"
        'systemd'
        'pacman'
    )

    backup=('etc/ssh/sshd_config.d/30-jappeos-live.conf')

    while IFS= read -r -d '' file; do
        relative_path="${file#"$startdir/config_live/scripts/"}"
        install -Dm755 "$file" "$pkgdir/usr/lib/jappeos/$relative_path"
    done < <(find "$startdir/config_live/scripts" -type f -print0)

    install -Dm644 \
        "$startdir/config_live/xdg/autostart/jappeos-installer.desktop" \
        "$pkgdir/etc/xdg/autostart/jappeos-installer.desktop"

    install -d "$pkgdir/etc/cloud"
    cp -R --no-preserve=ownership "$startdir/config_live/cloud/." \
        "$pkgdir/etc/cloud/"

    install -d "$pkgdir/etc/ssh"
    cp -R --no-preserve=ownership "$startdir/config_live/ssh/." \
        "$pkgdir/etc/ssh/"

    install -d "$pkgdir/etc/systemd/system-generators"
    cp -R --no-preserve=ownership "$startdir/config_live/system-generators/." \
        "$pkgdir/etc/systemd/system-generators/"

    install -d "$pkgdir/usr/lib/systemd"
    cp -R --no-preserve=ownership "$startdir/config_live/systemd/." \
        "$pkgdir/usr/lib/systemd/"

    install -Dm755 \
        "$startdir/config_live/usr/bin/Installation_guide" \
        "$pkgdir/usr/bin/Installation_guide"

    install -Dm644 \
        "$startdir/config_live/usr/local/share/livecd-sound/asound.conf.in" \
        "$pkgdir/usr/local/share/livecd-sound/asound.conf.in"
}

# If a particular release must change existing installations, we should use a one-time migration.
# For example, if version 1.1.0-1 deliberately changes the reflector policy, the base package’s post_upgrade could contain:
#post_upgrade() {
#    if (( $(vercmp "$2" '1.1.0-1') < 0 && $(vercmp "$1" '1.1.0-1') >= 0 )); then
#        if [[ -f /usr/lib/systemd/system/reflector.timer ]]; then
#            systemctl --root=/ preset reflector.service reflector.timer
#        fi
#    fi
#}