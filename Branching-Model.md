# Gitflow model (huidig)
![04 Hotfix branches](https://github.com/AnxietyAlly/frontend/assets/112655541/3ee9b9f0-077e-4851-ae69-8e849a9fced7)

Wij hebben Gitflow als branching model. Met Gitflow heb je een main branch, een develop branch, feature branches en release branches. Deze verschillende branches zorgen voor structuur en dat de main branch alleen wordt gebruikt als releases helemaal af zijn. Gitflow zorgt er ook voor dat je meerdere releases kan hebben.

# Branching models en workflows die we niet hebben gebruikt

## GitHub flow model

![GitHub flow](https://github.com/AnxietyAlly/frontend/assets/112655541/82f53c58-55f2-4f42-b6fd-ec49a675a863)

GitHub flow bevat alleen een main branch en feature branches, en dus geen develop. Alle pull requests gaan dus meteen naar main wat ervoor kan zorgen dat main onoverzichtelijk wordt. In vergelijking daarmee geeft Gitflow wat meer zekerheid, doordat alles eerst via de develop branch wordt geleid.

## GitLab flow model

![GitLab flow](https://github.com/AnxietyAlly/frontend/assets/112655541/aca92074-a930-49b5-9838-e6ff587b8599)

GitLab flow is een mix tussen GitHub flow en Gitflow. Het heeft een main branch en feature branches, maar naast de master branch ook nog pre-production en production branches. Deze pre-production en production branches laten je echter niet of best moeilijk meerdere releases tegelijkertijd hosten, wat voor ons project nodig was. Daarom hebben we niet voor dit model gekozen.

## Trunk Based Development (TBD)

![Trunk Based Development](https://github.com/AnxietyAlly/frontend/assets/112655541/6b2d619c-15b8-4f76-bdd4-4643349a8d28)

Bij trunk based development heb je eigenlijk 1 main branch en verschillende release branches. Commits horen direct naar de main branch te worden gepusht, of vanaf heel kort-levende feature branches worden gemerged. Omdat dit binnen een team veel verwarring en merge conflicten kan veroorzaken, tenzij het team erg ervaren is, hebben we niet voor dit model gekozen.