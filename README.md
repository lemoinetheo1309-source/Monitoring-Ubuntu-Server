# Monitoring-Ubuntu-Server

Mise en place d'une infrastructure de monitoring sur deux machines virtuelles Linux pour pratiquer la gestion réseau et le dépannage d'incidents.

Objectifs : 
1) Déployer 2 serveurs communicant sur un réseau local avec IP fixes.
2) Sécuriser les accès distants (SSH) et filtrer le flux grâce au pare-feu UFW
3) Installer et configurer la supervision (métriques systèmes et disponibilité)
4) Simulation d'incident tel que la perte de connexion ou des métriques systèmes.

Architecture : 

Srv01 (Supervision) | 192.168.0.236 | Prometheus port: 9090 | Grafana port: 3000, Uptime Kuma port: 3001 | SSH port: 22
Srv02 (Serveur supervisé) | 192.168.0.170 | Node Exporter port: 9100 | SSH port: 22

Technologies utilisées : 

Système: Ubuntu Server
Réseau & Sécurité : Netplan / SSH / UFW
Supervision : Prometheus / Grafana / Node Exporter / Uptime Kuma

Etapes de mise en place résumées : 

Déploiement des VM : Installation d'ubuntu server, configuration des interfaces réseau en IP satique via netplan.
Sécurisation : Activation du pare-feu (ufw) avec ouverture des ports nécessaires (22,3000,3001,9090,9100).
Collecte des métriques : Installation de "prometheus-node-exporter" sur srv02 et configuration de "prometheus.yml" sur srv01 pour le transfert de données.
Visualisation et alertes : Connexion de prometheus comme source de données dans Grafana et import de tableaux de bord (CPU,Ram,Disque,Réseau).
Ajout de sonds dans Uptime Kuma pour surveiller la disponibilité des services et du réseau.
Test de valdiation : Génération de charge CPU sur srv02 e vérification de la montée en charge en temps réel sur Grafana.

<img width="1915" height="937" alt="Capture d&#39;écran 2026-12-14 180510" src="https://github.com/user-attachments/assets/15ce8b1a-224e-4ad1-b873-e995620afec0" />
<img width="1917" height="942" alt="Capture d&#39;écran 2026-12-14 180451" src="https://github.com/user-attachments/assets/22827931-ab7a-477d-86dd-1d26478e647f" />
