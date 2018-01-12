HTTPS sai paigaldatud peamiselt kahte õpetust kasutades:
* [root õigustega kasutaja loomine (kolm esimest punkti)](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)
* [Let's Encrypti TLS/SSL sertifikaadi paigaldamine](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04)

Pärast neid juhiseid järgides suunatakse automaatselt https-iga lehele. Ilma https-ita pole võimalik lehte külastada. Toimivast sertifikaadist annab aimu see, et veebibrauseris algab aadress alati "https://"-iga.

Kui on soov, et veebisait oleks leitav ka kujul kui www on sees, siis DigitalOCeanis tegin mina seda nii lisades uue recordi:
1. digitalocean.com -> Networking
2. domeenide alt valida oma domeen
3. teha uus record, kus "hostname" on aadress koos www-ga (näiteks `www.midagi.ee`) ja "will direct to" alt valida oma droplet