Welcome to the socialitylab.github.io wiki! Here are changes we've made to Chulapa's Wandoo skin:
* Changed font weights in custom.scss and wandoo.scss
* Changed font size in navbar.html, which had no impact on anything except the site name (not other nav buttons)
* Did not bring in other skins or scss from Chulapa; if ever change skins, either need to add them there or delete e.g., _includes and _sass, so that Git Pages doesn't look there first before looking at the Chulapa code (see documentation from Jekyll: https://jekyllrb.com/docs/themes/#overriding-theme-defaults)