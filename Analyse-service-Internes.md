# Analyse du service Internes

Responsable : Louis De Wilde

Statut de l'étape : Pas commencée 

## Besoins techniques 
Mise en place d'un serveur web ERP gérant l'intranet
Mise en place d'un serveur résolveur
Mise en place d'plan d’adressage IP
Mise en place d'un serveur SOA interne
Mise en place d'un contrôle de trafic web
Mise en place d'un système de gestion des identités des employés au niveau des services internes

## Identification et comparaison des solutions possibles

Le réseau interne vas contenir 2 serveurs : le SOA et le résolveur.

Bind9
Le serveur DNS Bind est utilisé depuis longtemps et il est donc facile de trouver de la documentation. Bind9 est un logiciel open source. Ce sont les utilisateurs qui contribuent à le mettre à jour. Les serveurs BIND9 peuvent être récursifs afin d'interroger tour à tour les serveurs DNS nécessaires jusqu'à obtenir la réponse dans le but de pouvoir transmettre celle-ci à leur client.

Unbound
Unbound est un résolveur énormément utilisé bien que moins récurrent que Bind. Unbound est un résolveur DNS de validation, récursif et de mise en cache. Unbound est développé et maintenue a jour par NLnet Labs.

Unbound a été créé comme un ensemble de composants modulaires, de sorte que le DNS sécurisé et les stub-resolvers soient facilement et rapidement mis en place.

PowerDNS
PowerDNS est un serveur DNS fonctionnant sur la plupart des dérivés d'Unix. Il propose plusieurs backends différents. PowerDNS fournit un DNS faisant autorité, une résolution DNS, une API de gestion de zone et d'enregistrement et un outil de débogage. PowerDNS fournit des données DNS stockées dans des fichiers texte ou dans des bases de données.

Dnsmasq
Dnsmasq est un serveur DHCP léger et un transitaire DNS. Il est conçu pour fournir un DNS et si nécessaire un DHCP. Le serveur DHCP travaille avec le serveur DNS et permet aux machines avec des adresses allouées par le serveur DHCP d'apparaître dans le DNS . Dnsmasq prend en charge les normes Internet modernes IPv6, DNSSEC et l'amorçage du réseau avec prise en charge de BOOTP, PXE et TFTP.

Comparatif
server DNS	Recursive	Authoritative	Secondary mode	DNSSEC	Software gratuit	interface	Documentation
bind	oui	oui	oui	oui	oui	command	Très complète
Powerdns	oui	oui	oui	oui	oui	command	Complète
dnsmasq	partiel	non	oui	oui	oui	command	Complète
unbound	oui	oui	oui	oui	non	comman	Peu fournie

Intranet comparatif
Solution	Accès	Utilisation	Autres
Apache	Open source	Utilisation d'apache en parallèle avec Nginx	Alimente environ 46% des sites web, un des services web les plus fiables et ancien. Apache utilise une approche axée sur les processus et crée un nouveau thread pour chaque requête. Protection contre DDOS et attaque de force brute
Nginx	Open source	Avant, Nginx était un complément à Apache, maintenant c'est un serveur web complet	Utilise une approche évènementielle, donc plus rapide car traite plus de requête en même temps (environ 2 fois plus rapide selon les tests). Nginx est considéré comme plus sécurisé que Apache.
Lighttpd	Open source	Configuration simple pour des pages statiques	Rapide et évolutif , peu de documentation, problème de stabilité


## Choix et justification d'une solution

Parmi les candidats identifiés plus haut, présenter celui qui a été choisi.  Indiquez quels éléments ont permis de sélectionner cette solution particulière, et mettez en avant en quoi elle convient spécifiquement au besoin client.  

## Schéma du réseau WoodyToys

<Lien permettant l'affichage du schéma global>

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

- [] Installer le serveur, 
- [] Limiter les requêtes aux clients internes
- [] Ecrire le fichier de zone
- [] Connecter la base de données au serveur web
- [] ... 
