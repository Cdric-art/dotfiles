# Arch Linux · Xfce / X11 · Ghost Pastel

Session Xfce via Ly, Xfwm4, Thunar et Xarchiver. Inter pour le bureau, Iosevka Nerd Font Mono pour Kitty. KWallet reste le gestionnaire de secrets via Ly/PAM.

## Restauration sélective

- Sauvegarder les réglages existants. Restaurer `config/xfce4/` vers `~/.config/xfce4/` hors session Xfce, xfconfd arrêté. Vérifier les chemins utilisateur, le nom de la sortie et le fond `wallpapers/4-GhostPastel.png` à placer dans `~/Pictures/`.
- Reprendre les dossiers GTK, Rofi, Kitty et les autres applications souhaitées de `config/` dans `~/.config/`. Vérifier `mimeapps.list` : dossiers dans Thunar, archives dans Xarchiver.
- Installer `local/bin/arch-aide` dans `~/.local/bin/` avec le droit d’exécution. Super+K ouvre Rofi, Entrée copie la commande via xclip sans l’exécuter.
- Sur ce poste NVIDIA uniquement : `system/etc/X11/xorg.conf.d/90-nvidia-180hz.conf` correspond à `/etc/X11/xorg.conf.d/90-nvidia-180hz.conf` (root:root, 0644). Vérifier HDMI-0 et la prise en charge du 1920×1080 à 180 Hz avant restauration. Retirer ce fichier si l’écran change.

## Bureau

Super+Entrée : Kitty ; Super+Espace : Rofi ; Super+E : Thunar ; Super+B : Firefox ; Super+L : verrouiller. Super + cinq premières touches de la rangée AZERTY : bureaux ; ajouter Maj pour déplacer la fenêtre. Placement centré, titres à gauche, passage entre bureaux en déplaçant une fenêtre désactivé.

## Palette

| Rôle | Couleur |
|---|---|
| Fond | `#070506` |
| Surfaces | `#120e10` · `#1a1418` · `#2a2228` |
| Texte | `#ffffff` |
| Texte secondaire | `#836f79` |
| Accent | `#979fec` |
| Bleu / cyan | `#648ed0` · `#7c93dd` |
| Rouge / rose / magenta | `#b37580` · `#e095b5` · `#cd9dcf` |

## Ancienne configuration

`archives/hyprland/` est exclu de la restauration Xfce. Il conserve les anciens fichiers du dépôt, l’aide Wofi et la documentation historique. Pour reproduire la dernière session locale, superposer `derniere-session/` à `config/` dans une copie de cette archive (autolancement Hermes désactivé, trois bureaux persistants Waybar). Les chemins de l’ancien README sont historiques.
