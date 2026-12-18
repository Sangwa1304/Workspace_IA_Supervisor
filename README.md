# Workspace IA Supervisor

Bibliothèque personnelle de **skills réutilisables pour assistants IA**.

Ce dépôt n'est plus destiné au développement de l'ancien agent autonome. Il centralise des procédures, règles de travail et ressources portables qui peuvent être utilisées par différents assistants compatibles avec le format Agent Skills.

## Skills

| Skill | Objectif | État |
|---|---|---|
| [project-architecture-governance](skills/project-architecture-governance/SKILL.md) | Préserver les décisions du propriétaire et la cohérence d'un projet logiciel au fil des interventions IA. | Première version |

## Organisation

```text
skills/
  <skill-name>/
    SKILL.md
    references/
    assets/
    scripts/
```

Chaque skill est autonome. Son dossier contient son fichier `SKILL.md` et, si nécessaire, des références, modèles ou scripts.

## Principes de cette bibliothèque

- **Portabilité :** privilégier le format ouvert Agent Skills plutôt qu'une configuration propre à un seul assistant.
- **Autorité humaine :** une skill encadre le travail de l'IA, elle ne remplace pas les décisions de l'utilisateur.
- **Traçabilité :** les règles importantes, changements et validations doivent pouvoir être retrouvés.
- **Prudence :** aucune action destructive ou évolution de périmètre ne doit être déduite d'une simple suggestion.
- **Qualité :** chaque skill doit être relue et éprouvée sur des cas concrets avant d'être considérée comme stable.

## Format

Les skills suivent la spécification Agent Skills : [agentskills.io/specification](https://agentskills.io/specification).

La compatibilité réelle dépend toutefois de l'agent hôte et des outils qu'il expose.