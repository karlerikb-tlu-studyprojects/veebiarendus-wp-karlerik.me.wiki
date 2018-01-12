Sitemap-i jaoks kasutasin [heatmap.me](https://wordpress.org/plugins/heatmap-for-wp/) pluginat ning lihtne installeerimisjuhis on siin:
* [HeatMap Installation](https://wordpress.org/plugins/heatmap-for-wp/#installation)

Lisainfo:
* [Heatmapi kodulehel](https://heatmap.me/) tuleks registreerimiseks kasutada gmaili kontot mis ei ole TLÜ meiliaadress
* Võimalik, et heatmap tahab, et veebileht algaks www-ga, kuna mul oli kasutusel HTTPS, siis www-d aadressile ette pannes ei suunanud korralikult lehele, seega võib olla tarvis sellist suunamist

Kuna minul jookseb leht digitaloceanis, lisasin uue recordi:
1. digitalocean.com -> Networking
2. domeenide alt valida oma domeen
3. teha uus record, kus "hostname" on aadress koos www-ga (näiteks `www.midagi.ee`) ja "will direct to" alt valida oma droplet