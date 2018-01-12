Custom Post Type jaoks kasutasin [Toolset Types](https://wordpress.org/plugins/types/) pluginat, millega sai luua Post Type, kuid tasuta versiooniga tuleb ise seadistada lehed neid välju kuvama.

Loomiseks dashboardis olles:
* Toolset -> Add New Post Type
* sisesta post type nimi (oluline on slug)
* Save Post Type

Väljade lisamiseks:
* Toolset -> Post Fields -> Add New
* sisesta grupeeringu nimi
* Add New Field

Väljade kuvamiseks:
* leida üles WordPressi kaustas theme-ide folder (DigitalOceani Ubuntu serveris `var/www/html/wp-content/` ja installitud theme-i nimi)
* oma Theme-i kaustas leida fail `single.php`, see kopeerida ja nimetada ümber single-mingiposttypeslug (ehk kui loodud post type slug on `teos`, siis faili nimi on `single-teos.php`)
* `<?php echo types_render_field( "teose-suurus" ); ?>` kuvab lisatud välja slugiga `teose-suurus`

Kasutan Custom Post Type näiteks mingi maali [lehel](https://karlerik.me/teos/the-fall/).