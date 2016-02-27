# 2012

10:06 < A> mating  
10:07  * merlin8282 se dit que les gens devraient regarder la traduction anglais/français de "mating"  

***

11:56 < merlin8282> Quelles idées avez-vous pour nommer des salles de réunion (dans le domaine de l'informatique) ?  
11:56 < A> des noms de personnes qui ont apporté au monde de l info  
11:56 < A> genre la salle Gates  
11:56 < A> :)  
11:57 < merlin8282> "salle porte" ça le fait pas :p  
11:57 < merlin8282> à la limite, quand tu la fermes brutalement :p

***

12:26 < A> ça roule ?  
12:27 < merlin8282> ben... ma chaise à roulettes ne se meut pas, mais moi ça va bien  

***

09:41 < A> 'tain de radar auto et de regulateur  
09:41 < B> flash  
09:42 < B> je rajouterais putain de lyonnaise des eaux  
09:42 < merlin8282> B: pourquoi ? C'est eux qui flashent ?  

***

10:05 < A> Lu  
10:05 < merlin8282> (et approuvé)  

***

13:25 < A> c'est du francais ?  
13:25 < B> c'est noël  
13:37 < merlin8282> ma mère ?  
13:38 < merlin8282> (que celui qui n'a jamais dit une seule bêtise de sa vie me jette la première bière)  
13:39  * C jette 3 bieres sur merlin8282  
13:39 < C> (vides bien evidemment)  

***

14:50 < A> ça me fait penser au support sur des canaux irc de distributions linux  
14:50 < A> « j'ai un problème avec firefox »  
14:50 < A> et aucune autre info  
14:50 < merlin8282> A: bah quoi, ils pourraient très bien juste dire "firefox"

***

09:58  * A offre le cafe ;)  
10:02  * merlin8282 ne voudrait pas pinailler mais ce serait chouette s'il pouvait avoir un chocolat chaud  

***

15:50 < merlin8282> A: j'ai fait un peu de asterisk  
15:51 < merlin8282> après, suis-je calé... ça dépend de ta question :p  
15:51  * merlin8282 se cale dans son fauteuil  

***

16:10 < merlin8282> "scp", c'est "Super Comme Programme"...  

***

09:32 < A> tu bosses à la Winner Society Corporation of Publicité ?  
09:33 < merlin8282> A: tu te rends compte que les initiales de ton truc, là, c'est celles de WinSCP ?  
09:33 < A> C'est quoi Win ?  
09:34 < B> du vin pas fini ?  

***

09:21 < merlin8282> Bonjour ici  
09:21 < A> enchanté ;)  
09:21 < merlin8282> eh oui, j'en chante ;-)  
09:22 < merlin8282> (la la laaaaa, tatatatatatatataaaaaaaaa !)  

***

14:49  * merlin8282 va ouvrir #frsag-fr  

***

14:57 < A> je parie que vous connaissez pas "il y a 10 sortes de gens"  
14:58 < merlin8282> A: ceux qui connaissent le binaire et lezautres :p  
14:58 < A> naan, ceux qui savent lire le ternaire, ceux qui savent pas et ceux qui confondent avec le binaire :)  
14:59 < merlin8282> A: ouais mais du ternaire balancé alors :p  
15:00 < A> moi je vais jamais dans les arbres  
15:01 < B> A: meme pas pour faucher des cerises ? ;)  
15:04 < A> lao tseu a dit, si tu as faim assieds toi sous un pommier, une pomme finira par tomber  
15:20 < A> alias cat="echo 'miaou'" vivement le premier avril que je la recase  
15:24 < merlin8282> ouais mais Lao Tseu il a jamais mangé de cerise, je parie...  
15:27 < A> lao tseu c'était un branleur, il a quand meme dit que voyager c'était mauvais  

***

13:09 < A> Bon les gars c est pas marrant, reparez meteofrance.com  
13:10  * merlin8282 jette un sort sur les serveurs de meteo.fr  
[...]  
13:14 < merlin8282> enfin bon, j'irais pas jusqu'à dire que leurs prévisions sont bonnes, mais le site en lui-même a l'air de marcher.  
13:15 < A> a une epoque, pendant 3 semaines, ils annoncaient de la pluie chez moi  
13:15 < A> pendant 3semaines j ai pris ma combinaison de pluie  
13:15 < A> j ai pas pris une goutte  
13:16 < A> je leur ai propose un jeu de tarot  
13:16 < A> et du coup j ai arrete de prendre la combi pour rien  
13:16 < A> et j ai pris la flotte sur la gueule  
13:16 < A> c etait inevitable, a force de se planter, ils allaient finir par avoir raison  
[...]  
13:18 < A> car ici c est pas la pluie, la neige et le verglas notre probleme, c est le comportement des gens quand il tombe 3 gouttes  
13:19 < A> "ah il pleut et il fait tres sombre! alors je vais pas mettre mes feux, ni utiliser les clignotants, et je vais changer de direction au dernier moment"  
13:20 < merlin8282> A: tout à fait, mais comme on dit, y'a des cons partout  
13:20 < merlin8282> (surtout quand il pleut XD)  
13:20 < A> bah ici j ai l impression qu ils sont comme les vers de terre  
13:20 < A> ca sort les jours de pluie  
13:21 < merlin8282> ah, je croyais que comme les vers de terre, ils ne mettent pas les clignotants  

***

09:24 < A> dites, c'est quoi la commande / technique pour vérifier si on a pas des IP ou des macs en double sur un lan ?  
09:27 < B> A: arp -a  
09:27 < B> tu fais des broadcasts et arp -a  
09:28 < B> si t as un doute sur une ip, tu la ping  
09:28 < B> la command ping t avertira des dups d icmp_seq  
09:29 < C> B: c'est valide que si tu a 2 machines qui ont la même IP & la même mac  
09:29 < B> non pas la meme mac  
09:29 < C> si 2 machines ont la même IP & une mac différente, tu n'enverras ton request qu'a la machine dans ta table ARP  
09:30 < C> et si 2 machines ont la même mac, celle qui va recevoir le request sans avoir l'IP va le dropper  
09:30 < B> ah je suis alle un peu vite  
09:30 < B> bah ping -b =)  
09:31 < merlin8282> ping -b égale parenthèse  
09:31 < merlin8282> jamais vu  

***

15:55 < A> "Don't code today what you can't debug tomorrow"  
16:00 < merlin8282> A: sauf si c'est pas toi qui débugge  

***

14:33 < A> selon vous un freeze régulier d'un client nfs sur linux ca peut venir de quoi ?  
14:34 < merlin8282> A: la clim  

***

09:41 < merlin8282> Bonjour à tous les clavardeurs, geeks, libristes, petit(e)s et grand(e)s, lutins, elfes fées trolls et autres (oui oui, je sais qu'il y en a !)  
10:14 < A> merlin8282: il faut pas parler des autres, sur internet personne ne sais que je suis un chat  

***

# 2013

***

11:08 < A> c'est bien, les vacances  
11:12 < B> ca coute des sioux  
11:12 < A> ouais mais c'est l'occasion de voir des indiens  

***

14:51 < A> par contre moi je cherche un peu de ram éventuellement  
14:53 < B> mange du poisson  
15:00  * merlin8282 insère un turbot dans un slot RAM de son ordi  
15:01 < B> ca va toujours plus vite avec le turbo  
15:02  * A se rapelle l'époque ou tu pouvais activer des turbo dans le bios  
15:03 < A> je crois même que j'avais un pote qui pouvait activer un turbo avec un genre de bouton on/off  
15:03 < C> avec le bouton turbo !  
15:03 < C> sur les 486, activation du fpu externe  
15:03 < C> de mémoire  
15:03 < A> ouais !  
15:03 < merlin8282> yess  
15:03 < A> ha je savais pas que ça faisait  
15:03 < C> moi je me rappel du cache cpu sur les cm  
15:04 < A> mais je me disai "quel intérêt de désactiver le turbo"...  
15:04 < merlin8282> C: ouais, moi j'ai aussi un cache CPU, c'est un bout de plastique qui le recouvre  

***

15:48 < A> en fait je cherche à être prévenu des failles nginx django java tout ça, sans m'inscrire à toutes les ML de la planete  
15:48 < A> j'ai bien les DSA debian mais c'est pas proactif  
15:50 < A> B: je pense que je cherche la base CVE global quoi  
15:50 < A> http://cve.mitre.org/compatible/alerts_announcements.html  
15:50 < A> donc ça, i suppose  
15:51 < merlin8282> iSuppose, c'est des suppositoires Apple ?  

***

11:21  * A se considère en pause lorsqu'il tape une ligne sur irc  
11:22  * merlin8282 se considère en pause quand il n'arrive plus à bouger  

***

12:28 < A> pu****, je me fais chier, c'est horrible  
12:30 < B> A: code moi une lib qui utilise ecore et libssh, pour pouvoir avoir des events sur libssh, et s en servir en async dans les apps  
12:32 < A> B: un truc que je sais faire peut être ?  
12:32 < B> bah ca t apprendra a le faire =)  
12:32 < B> c est encore mieux  
12:33 < merlin8282> ou sinon tu peux élaborer un plan démoniaque pour dominer le monde  

***

10:59 < A> bondour :)  
11:00 < B> boudur?  
11:00 < A> a prononcer avec l'accent chinois  
11:01 < merlin8282> le smiley, on le prononce comment avec l'accent chinois ?  
11:01 < merlin8282> |) ?  
11:06 < C> bonzour aussi  
11:07 < B> merlin8282: manque le chapeau d epoque : <|)  
11:11 < A> lol  
11:13 < B> merlin8282: sinon ton smiley ressemble beaucoup a l animateur de l emission capital  
11:13 < B> avec ses gros sourcils  
11:17 < C> http://piratesourcil.blogspot.fr/ ?  
11:30 < D> B: ça fait un paquet d'années que c'est plus Emmanuel Chain qui présente :)  
11:30 < B> baaaheuuuuu  
11:30 < B> peut etre, je ne regarde pas  
11:34 < merlin8282> maintenant, c'est Emmanuel Table  
11:37 < B> ah on reste dans l emmanuel  
11:37 < B> on change pas tout d un coup  
11:43 < merlin8282> B: c'est le jeu de mots pourri de l'année 2013, en rapport avec ipchains/iptables...  
11:43  * merlin8282 vous autorise à balancer tomates et œufs pourris  
11:43 < B> ah bah non du coup moi je l aime bien  
11:44 < B> mais elle est pas evidente  
11:44 < B> maintenant que je l ai comprise, ca va  
11:45 < B> mais faut dire que j aime bien quand c est nul a partir du moment que c est fait en ayant conscience de ce fait.  

***

16:36 < A> hey quelqu'un aurait des retours sur de la supervision windows powered (parc essentielement windows donc faudrait un outil qui tourne sous windows) ?  
16:38 < B> y dit des gros mots le monsieur  
16:40 < merlin8282> B: c'est le mot "supervision" que tu comprends pas ?  
16:40 < B> merlin8282: windows  

***

11:14 < A> c'est galère de pas trouver la source de son problème  
11:14 < A> vous faites comment vous ?  
11:14 < merlin8282> j'appelle un sourcier  
11:15 < B> je consulte un shaman  
11:15 < A> un consultant quoi  

***

10:58  * A vient d'exploser son siège de bureau...  
10:58 < merlin8282> A: bosse debout  
10:59 < C> arrete de grossir  
10:59 < B> A: met toi à genou  
10:59 < B> comme à l'église  
10:59 < B> incline toi devant NFS  
10:59 < A> =)  

***

11:10 -!- Netsplit *.net <-> *.split quits: A\`2  
11:10 -!- A\`3 [~A\@w.x.y.z] has joined #frsag  
11:10 < merlin8282> A\`3: tu imagines comment j'en suis arrivé à merlin8282...  
11:10 < A\`3> \o/  
11:11 < B> erf, mais pourquoi vous changez ?  
11:11 < merlin8282> B: personne t'a jamais dit "+1" ?  
11:11 < C> héhé  
11:11 < A\`3> j'ai pas volontairement changé hein, me suis juste fait virer comme un malpropre :p  
11:12 < merlin8282> et puis, comme tu le sais, "y'a que les cons qui ne changent pas d'avis" (et ce qui suit...)  

***

11:14 < A> ces gens ils savent pas ce qu'il veulent, ils veulent que je donne un nom a leur vm et ils me disent pas quoi "comme tu veux" alors je les appelle zglorg1  
11:15 < A> zglorg2 ...  
11:15 < A> et la ils sont pas content  
11:15 < B> étonnant :p  
11:17 < merlin8282> :))  
11:17 < C> ils auraient préféré zorglub à la place de zglorg c'est pour ca  
11:17 < merlin8282> non, moi je pense plutôt qu'ils auraient voulu la première lettre en majuscule.  
11:18 < A> pour le dns, ca change pas grand chose :)  
11:19 < C> merlin8282: ah oui pas pensé a ça  
11:20 < merlin8282> A: la prochaine fois, utilise uniquement une combinaison des caractères suivants lI1t 0OQD 8B  
11:20 < merlin8282> genre lIll1l1Il1  
11:20 < A> pas con, j'y penserai  
[...]  
11:21 < D> A: fallait la nommer "commetuveux"  
11:21 < A> je verrai plus une tradution binaire : I011ilo  
11:21 < E> A: sinon y a le binaire ;p  
11:38 < A> je préfère les décimales de pi  

***

11:04 < A> B: j'ai vu tes collègues hier  
11:09 < B> ah ah bourré ou sobre ?  
11:09 < A> B: ils avaient pas l'air frais  
11:10 < A> c'était hier matin  
11:10 < merlin8282> avec un 's' à "bourré" ça concernerait les collègues, mais là tu veux dire qu'il s'agit de A ;-)  
11:11 < B> merlin8282: héhé t'inquiète les collègues comme A ont un gros passif d'alcoolos :-)  

***

13:04 < A> bon j ai un patch relou a ecrire donc je passe en mode authiste  
13:04 < merlin8282> authiste ? Tu authentifies les gens ?  

***

11:04 < A> B: yep, c'est pour ça qu'il faut tester, tester et encore tester...  
11:05 < merlin8282> ...et une fois que tu arrives au test ultime (le test aux stérones), tu deviens un vrai homme  

***

16:37 < merlin8282> genre A tout le monde sait que c'est un bot  
16:38 < A> merlin8282: s'toi le bot  

***

14:43 < A> c'est un peu casse couille un travailleur remote...  
14:44 < merlin8282> c'est toujours mieux qu'un glandeur remote :p  

***

17:46 < A> t'façon j'aime pas redhat  
17:48  * merlin8282 lance un chapeau bleu sur A  

***

