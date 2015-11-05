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
13:38 < merlin8282> (que celui qu in'a jamais dit une seule bêtise de sa vie me jette la première bière)  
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
09:28 < B> si t as un doute sur un ip, tu la ping  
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

