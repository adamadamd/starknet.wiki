# La Revolution STARKNET
## Introduction
![](https://starkware.co/wp-content/uploads/2023/02/SN-Linear-Gradient-1.png)
Starknet est un Rollup de Validité de couche 2. Il offre une grande capacité de traitement, des coûts de gaz réduits et maintient les niveaux de sécurité de la couche 1 d'Ethereum.
Lorsqu'on a un puzzle de sudoku, vérifier une solution est plus facile que le résoudre à partir de zéro. Si notre objectif est de convaincre les gens de l'affirmation "ce puzzle a été résolu", nous pouvons économiser beaucoup de calculs en ayant une personne qui calcule une solution, puis la propage aux autres pour vérification. Dans cette stratégie, chaque calcul d'une solution devient un événement ponctuel qui ne nécessite pas de réplication par la société. Dans un esprit similaire, Starknet élargit Ethereum en remplaçant les calculs lourds de la couche 1 par des vérifications plus légères (et donc moins chères !) de la couche 1 à l'aide de preuves STARK calculées hors chaîne.
## Comment cela fonctionne
Avec l'analogie précédente à l'esprit, il est temps d'aborder quelques termes techniques. Starknet est un Rollup de Validité sans permission (également connu sous le nom de "ZK-Rollup") qui prend en charge les calculs généraux et fonctionne actuellement en production en tant que réseau de couche 2 sur Ethereum. La sécurité finale de Starknet en couche 1 est assurée par son utilisation du système de preuve cryptographique le plus sûr et le plus évolutif - STARK.

Les contrats Starknet sont (pour la plupart) rédigés en langage Cairo - un langage de programmation Turing complet conçu pour les preuves STARK.
Ecosysteme de Starknet

### A quoi servent les jetons/tokens starknet

Le jeton Starknet sera utilisé pour payer les frais de transaction, la participation au protocole Starknet et la participation à la gouvernance. La justification de chacun de ces services publics est présentée dans notre [proposition de décentralisation](https://medium.com/starkware/part-2-a-decentralization-and-governance-proposal-for-starknet-23e335645778) , dans la section intitulée « À quoi serviront les jetons ? »
Chaines applicables
Les Starknet Appchains sont des instances de Starknet qui alimentent une application spécifique (ou une multitude d'applications). La configuration d'une chaîne d'applications Starknet peut être effectuée de plusieurs manières à l'aide [de Starknet Stack](https://starkware.co/resource/the-starknet-stacks-growth-spurt/) . 
 
 L'exploitation d'une chaîne d'applications Starknet spécifique à l'application permet de configurer la taille de bloc du réseau, la latence, le mode de disponibilité des données, les frais, le mécanisme de consensus, etc., en fonction des exigences uniques de l'application. Les Appchains permettent également la mise en œuvre de fonctionnalités et de logiques uniques qui ne sont pas disponibles sur le réseau public Starknet. 
 
 En plus de la configuration ajustée et des fonctionnalités uniques, les appchains bénéficient de la technologie de Starknet, notamment d'un débit massif, de l'abstraction de compte natif et du niveau de sécurité Ethereum, ainsi que des outils et de l'infrastructure qui font partie du réseau public.

### Confidentialité et Starknet
Actuellement, les transactions Starknet et leurs charges utiles sont visibles sur le réseau de la même manière qu'elles le sont sur Ethereum.
Il est possible de déployer divers protocoles de confidentialité sur Starknet, qui offriront une confidentialité totale à tous les participants du réseau. Étant donné que ces protocoles nécessitent généralement beaucoup de calculs, ils bénéficieront grandement de l'évolutivité de Starknet.

