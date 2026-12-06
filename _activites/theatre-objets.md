---
titre: "La matière s’anime"
sous_titre: "Théâtre de marionnettes"
discipline: musique-web
section: projets
categorie: "Multidisciplinarité"
apprentissages: ["Créativité", "Techniques théâtrales", "Modes de théâtralisation"]
ordre: 2
realisation: "Réalisation en équipe"
niveau: "À partir du 3e cycle du primaire"
duree: "De 3 à 4 périodes"
image: "/images/2024/06/theatre-objets-scaled.jpg"
gratuite: true
source: https://fonofone.org/activite/theatre-objets/
mise_en_page: fonofone
bandeau: /images/bandeaux/theatre-objets-scaled.jpg
etiquette: "Musique-en ligne"
console_nom: Fono-image
console: https://fonofone.artificiel.org/fonoimage/?version=1&activite=https://yves-fonofone.github.io/site-fonofone-revision/fonoimage/user-6-fonofile-1718908979.fnmg
qr_code: /images/2024/06/objets-animes.png
---

<section class="rangee--egale">
<div class="encadre encadre--blanc" markdown="1">

Projet réalisé par [Karine St-Arnaud](https://www.theatresouslamain.com/theatresouslamain.com/Accueil.html){:target="_blank" rel="noopener"}, comédienne et marionnettiste, et [Yves Daoust](https://electrocd.com/fr/artiste/daoust_yv/yves-daoust){:target="_blank" rel="noopener"}, compositeur.

</div>
<div>
<div class="video"><iframe src="https://player.vimeo.com/video/928122966?h=27d135d1dd&badge=0&autopause=0&player_id=0&app_id=58479&dnt=1" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="Vidéo"></iframe></div>
</div>
</section>

<section class="encadre encadre--blanc" style="margin-top: 100px; color: #222" markdown="1">

#### Notre démarche artistique
{: style="color: #222; font-weight: 700"}

Notre objectif était de créer des petites scènes de théâtre d'objets à partir de matières et corps sonores qu'on trouve autour de soi : papier, bouts de bois, emballage polystyrène, bouteilles, assiettes d'aluminium, boite à musique... objets s'animant momentanément pour vivre un petit drame éphémère.

Le travail s'est effectué en un aller-retour constant entre des moments improvisés de Karine et, en réponse, des propositions sonores de Yves, se concrétisant finalement en une forme achevée, qu'il restait à interpréter.

Voici le fruit de ce travail !

</section>

<div class="videos-4">
<div class="video-bloc">
<div class="video"><iframe src="https://player.vimeo.com/video/928122200?h=f084e44489&badge=0&autopause=0&player_id=0&app_id=58479&dnt=1" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="Vidéo"></iframe></div>
<button type="button" class="video-agrandir">Agrandir ⤢</button>
</div>
<div class="video-bloc">
<div class="video"><iframe src="https://player.vimeo.com/video/928122124?h=77d34f10a4&badge=0&autopause=0&player_id=0&app_id=58479&dnt=1" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="Vidéo"></iframe></div>
<button type="button" class="video-agrandir">Agrandir ⤢</button>
</div>
<div class="video-bloc">
<div class="video"><iframe src="https://player.vimeo.com/video/928122018?h=12eedff0c7&badge=0&autopause=0&player_id=0&app_id=58479&dnt=1" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="Vidéo"></iframe></div>
<button type="button" class="video-agrandir">Agrandir ⤢</button>
</div>
<div class="video-bloc">
<div class="video"><iframe src="https://player.vimeo.com/video/928121962?h=a0560a9fa2&badge=0&autopause=0&player_id=0&app_id=58479&dnt=1" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen loading="lazy" title="Vidéo"></iframe></div>
<button type="button" class="video-agrandir">Agrandir ⤢</button>
</div>
</div>

<script>
// « Agrandir » : ouvre la vidéo en grand par-dessus la page (Échap, × ou clic à côté pour fermer)
document.querySelectorAll('.video-agrandir').forEach(function (b) {
  b.addEventListener('click', function () {
    var src = b.parentNode.querySelector('iframe').src;
    var fond = document.createElement('div');
    fond.className = 'video-grande';
    fond.innerHTML = '<div class="video-grande__cadre"><button type="button" class="video-grande__fermer" aria-label="Fermer">×</button>' +
      '<div class="video"><iframe src="' + src + (src.indexOf('?') < 0 ? '?' : '&') + 'autoplay=1" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen title="Vidéo"></iframe></div></div>';
    function fermer() { fond.remove(); document.removeEventListener('keydown', touche); }
    function touche(e) { if (e.key === 'Escape') fermer(); }
    fond.addEventListener('click', function (e) { if (e.target === fond || e.target.className === 'video-grande__fermer') fermer(); });
    document.addEventListener('keydown', touche);
    document.body.appendChild(fond);
  });
});
</script>

### À réaliser en classe
{: style="margin-top: 100px"}

## Description

<section class="encadre encadre--description" markdown="1">
<div class="encadre__texte" markdown="1">

- Réalisation en équipe
- À partir du 3e cycle du primaire
- De 3 à 4 périodes

Créer une courte saynète théâtrale et musicale et fabriquer un dispositif scénographique simple dans lequel un personnage doit évoluer et se déplacer pour atteindre un objectif.

Suite interdisciplinaire : en cours de français, demander à l'élève d'écrire une histoire ou un poème inspiré de la saynète à laquelle il/elle a particip

[< Propositions de réalisation](#realisation)

</div>
</section>

{% include consoles.html %}

<section class="rangee" markdown="1">
<div class="rangee__principal" markdown="1">

## Intentions pédagogiques

- Amener l’élève à créer avec de la matière inanimée un personnage expressif : par sa respiration, sa démarche et la direction du regard.

</div>
<aside class="encadre encadre--blanc" markdown="1">

### Niveau suggéré

- À partir du 3e cycle du primaire

</aside>
</section>

<section class="rangee" markdown="1">
<div class="rangee__principal" markdown="1">

## Objectifs d'apprentissage

Au terme de l'activité:

- L’élève sera capable d’utiliser des éléments de matières différentes pour créer un personnage.
- L’élève sera capable de donner vie au personnage par sa manipulation de l’objet.
- L’élève sera capable de créer une courte séquence sonorisée pour rendre le personnage expressif.-L’élève sera capable de collaborer avec ses pairs pour créer un dialogue entre le son et le mouvement.

</div>
<aside class="encadre encadre--blanc" markdown="1">

### Savoirs essentiels

- Technique théâtrale : marionnette
- Personnification : respiration, direction du regard, démarche
- Environnement sonore : bruitage
- Mode de théâtralisation : objet ludique

</aside>
</section>

## Repères et ressources culturelles

<section class="encadre encadre--blanc encadre--reperes-texte" markdown="1">

### [Donner vie à un objet - Benjamin Déziel](https://www.youtube.com/watch?v=WJB3H_leJUY){:target="_blank" rel="noopener"}

### [Contes ZEN - Théâtre de la pire espèce](https://pire-espece.com/spectacles/contes-zen-du-potager/){:target="_blank" rel="noopener"}

</section>

<h2 id="realisation">Propositions de réalisation</h2>

<section class="encadre encadre--blanc encadre--bloc" markdown="1">

#### En guise de préparation

L’enseignant.e crée des équipes de quatre et détermine la durée de la préparation.

Consignes de jeu :

- Faire apparaître un personnage.
- Celui-ci doit partir d’un point A pour se rendre à un point B.
- En chemin, trouver trois façons différentes de le déplacer.
- Quand il est rendu au point B, il doit avoir une réaction claire (joie, tristesse, découragement, impatience, déception, peur, surprise, dégoût, rire, etc.).
- La scène doit être sans paroles, mais il peut y avoir des expressions vocales -(*hum! -Hum? -Oh! -Ahhh!* ...)

Consignes de sonorisation :

- Les sons doivent participer à l’action dramatique en provoquant les actions dramatiques ou en réagissant à celles-ci.
- Si on le souhaite, on peut installer une trame sonore de fond.

</section>

<section class="encadre encadre--blanc encadre--options" markdown="1">
<div class="options__col" markdown="1">

#### Réalisation

<p class="etape-num">1.</p>

- Déterminer les rôles de chacun :<br>- manipulation de la marionnette et des objets<br>- sonorisation et performance en direct au Fono-image.
- Explorer différentes matières trouvées dans le local, en imaginant comment les animer.
- Créer le personnage
- Créer le scénario : imaginer un dispositif scénographique simple avec des ouvertures, des cachettes, des obstacles, des glissades, des amas, etc.
- Trouver (ou fabriquer) les sons en s’entendant sur leur interaction avec l’action dramatique et organiser leur disposition sur le « Fono-image ».

<p class="etape-num">2.</p>

- Répéter la saynète (gestes et sons) et ajuster si nécessaire.

<p class="etape-num">3.</p>

- Chaque équipe présente sa saynète devant la classe.<br>*(Il est chaudement recommandé de filmer la performance -on peut tout simplement utiliser son téléphone).*

</div>
<div class="options__col" markdown="1">

#### Suggestions de rétroaction/objectivation

- L'histoire: *peux-tu décrire ton scénario?*
- *Comment qualifierais-tu ta performance au regard de ton scénario, entre " très réussie" et "complètement ratée"?*
- Relation entre les sons et les actions : *quelle a été ta stratégie? Dans quelle mesure est-ce réussi? Qu'est-ce qui pourrait être amélioré?*
- À l'ensemble du groupe : *quelle est votre lecture de cette saynète?*

#### Piste d'évaluation
{: style="margin-top: 48px"}

- Efficacité de l’utilisation des connaissances liées aux éléments techniques et aux modes de théâtralisation.

</div>
</section>

