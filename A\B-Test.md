A\B Testi jaoks kasutasin suuresti [õpetust](https://thrivethemes.com/split-test-landing-pages/) välja arvatud see osa kui tuli eksperimendi kood headerisse sisestada. Kuna mul ei töötanud mingil põhjusel ükski plugin millega eksperimendikoodi sisestada enne google analyticsi koodi (ja google analyticsi koodi ka ei õnnestunud nendega lisada), lisasin manuaalselt läbi selle [õpetuse](https://blog.templatetoaster.com/wordpress-custom-header-per-page/).

A\B Test on käivitatud [kontakt](https://karlerik.me/kontakt/) lehel, kus ühel lehel on üks väli juures (pealkirja väli), teisel eemaldatud.

Kokkuvõtvalt:
* (Google Analyticsis) Admin -> Goals -> New Goal
* (Seejärel tagasi) Home -> Behavior -> Experiments -> Create Experiment
* Manuaalselt tegin uue headeri [kontakt](https://karlerik.me/kontakt) lehe jaoks ja lisasin headerile esimeseks asjaks google experiment koodi
  * tegin header-kontakt.php faili
  * lisasin sinna google eksperiment koodi
  * avasin page.php faili
  * asendasin `get_header();` osa koodiga `if(is_page(kontakt))
{
get_header('kontakt');
}
else
{
get_header();
}
wp_head();`

[Originaalleht](https://karlerik.me/kontakt/) ja [Variatsioonileht](https://karlerik.me/kontaktvorm/).

![](https://github.com/karlerikb/veebiarendus-wp-karlerik.me/blob/master/abtest2.png)

![](https://github.com/karlerikb/veebiarendus-wp-karlerik.me/blob/master/abtest3.png)