# humanizer-fr

Skill qui retire les marqueurs d'écriture IA d'un texte français sans changer ce qu'il dit, dans le style voulu.

Adaptation française de [blader/humanizer](https://github.com/blader/humanizer) 3.1.0. La numérotation des motifs 1 à 26 suit celle de l'original pour faciliter les mises à jour ; les motifs 27 et 28 sont propres au français.

## Styles

| Style | Pour |
|---|---|
| neutre | encyclopédie, documentation, README ; par défaut |
| journalistique | article d'actualité, reportage, interview, communiqué, tribune |
| web | site vitrine, landing page, fiche produit, FAQ |
| roman | roman, nouvelle, conte, fanfiction |
| naturel | Slack, Teams, courriel informel, forum, blog perso |
| sms | SMS, WhatsApp, Messenger, Discord |
| professionnel | courriel pro, lettre, note, compte rendu, rapport |
| linkedin | posts sur les réseaux sociaux professionnels |
| académique | mémoire, rapport d'alternance, dissertation, article |

Chaque fiche (`references/styles/`) décrit les conventions du genre, les règles du cœur qui ne s'y appliquent plus (la chute en journalisme, l'annonce du plan dans un mémoire, les paragraphes d'une ligne sur LinkedIn…), les tics d'IA propres au genre, un exemple avant/après et ses sources. Seule la fiche du style choisi est chargée.

Le skill sait aussi changer de style : « fais-en un post LinkedIn », « réécris ce mail en SMS ».

## Ce qui change par rapport à l'original

- Exemples avant/après réécrits en français, pas traduits mot à mot.
- §1 couvre aussi le slogan « X, sans Y » (« Votre déménagement à Lyon, sans le stress. ») et ses cousins « X, autrement », « X, tout simplement ».
- §8 respecte l'incise et le tiret de dialogue de la typographie française.
- §10 « Style nominal en cascade » remplace les mots composés à trait d'union, sans objet en français.
- §11 ajoute la fausse agentivité (« la solution permet de », « les données révèlent »), reprise de stop-ai-slop-jp.
- §15 vise les participes présents plaqués (« …, permettant ainsi de »).
- §21 « Typographie anglaise dans un texte français » remplace la règle sur les guillemets courbes, qui serait fausse en français.
- §27 Connecteurs logiques en série. §28 Calques de l'anglais. §29 Faux concret : l'image humaine que n'importe quel concurrent pourrait signer (« un vrai humain au bout du fil »).

## Installation

Claude Code :

```bash
cp -r humanizer-fr ~/.claude/skills/
```

claude.ai : importer le zip du dossier complet dans les skills de ton compte.

Installe toujours le dossier entier : sans `references/styles/`, le skill tourne avec ses seules règles générales et ignore les fiches de style. Vérifie aussi la copie qu'utilise Claude Code : la version synchronisée depuis claude.ai (`~/.claude/skills/synced/`) peut ne contenir que `SKILL.md`. Dans ce cas, installe une copie locale dans `~/.claude/skills/humanizer-fr/` et désactive la version synchronisée pour éviter deux skills du même nom.

## Utilisation

```text
/humanizer-fr web
[texte à corriger]
```

Sans style précisé, le skill demande d'abord quel type de texte tu veux rédiger ou reformuler, puis te suggère le style qui convient et attend ta confirmation. Si la destination est déjà claire dans ta demande, il saute la question et propose directement un style. En mode fichier ou sans possibilité de répondre, il déduit le style et dit lequel il a appliqué. Pour calquer ton style personnel, colle d'abord deux ou trois paragraphes que tu as écrits toi-même : l'échantillon prime sur la fiche.

## Licence

MIT, voir `LICENSE`. Copyright de l'original conservé.
