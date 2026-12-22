# Unraid templates for aesthete and PanelGlide

The Docker templates for installing [aesthete](https://github.com/rgathub/aesthete) and [PanelGlide](https://github.com/rgathub/panelglide) from Unraid's Community Applications.

| App | Template | Project |
|-----|----------|---------|
| aesthete: one shared slideshow of pictures and videos, streamed live to every screen | [aesthete.xml](aesthete.xml) | [rgathub/aesthete](https://github.com/rgathub/aesthete) |
| PanelGlide: a comic reader that moves from panel to panel | [panelglide.xml](panelglide.xml) | [rgathub/panelglide](https://github.com/rgathub/panelglide) |

To try a template before it is in Community Applications, copy it to
`/boot/config/plugins/dockerMan/templates-user/my-<name>.xml` on the server, then pick it
under Docker → Add Container → Template. The GPU choice appears only in Community Applications;
here, copy the GPU's options from the template's `<ExtraParams>` into *Extra Parameters*.

The comic pages in PanelGlide's screenshots are by Winsor McCay (1905 to 1907), in the public domain, from Wikimedia Commons.
