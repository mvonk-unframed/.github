# GitFlow Workflow Template

Deze workflow template automatiseert de GitFlow workflow voor alle repositories in de organisatie.

## Wat doet deze template?

De GitFlow workflow template automatiseert de volgende processen:

### 🌟 Feature Branches
- **Trigger:** Push naar `feature/*` branches
- **Actie:** Maakt automatisch een Pull Request naar `develop`
- **Bevat:** Uitgebreide PR beschrijving met checklist

### 🚀 Release Branches
- **Trigger:** Push naar `release/*` branches
- **Actie:** Maakt automatisch een Pull Request naar `main`/`master`
- **Bevat:** Release checklist en versie informatie

### 🚨 Hotfix Branches
- **Trigger:** Push naar `hotfix/*` branches
- **Actie:** Maakt automatisch een Pull Request naar `main`/`master`
- **Bevat:** Urgente hotfix checklist en impact assessment

### 🔄 Synchronisatie
- **Trigger:** Push naar `main`/`master`
- **Actie:** Synchroniseert automatisch wijzigingen naar `develop`
- **Fallback:** Maakt `develop` branch aan als deze niet bestaat

## Gebruik

### Voor Repository Eigenaren
1. Ga naar je repository
2. Klik op "Actions" tab
3. Klik op "New workflow"
4. Selecteer "GitFlow Automation" uit de organisatie templates
5. Commit de workflow

### Voor Ontwikkelaars
1. Maak feature branches aan met prefix `feature/`
   ```bash
   git checkout -b feature/nieuwe-functionaliteit
   ```

2. Maak release branches aan met prefix `release/`
   ```bash
   git checkout -b release/v1.2.0
   ```

3. Maak hotfix branches aan met prefix `hotfix/`
   ```bash
   git checkout -b hotfix/kritieke-bug-fix
   ```

## Branch Structuur

```
main/master     ← Productie code
    ↑
develop         ← Integratie branch
    ↑
feature/*       ← Nieuwe functionaliteiten
release/*       ← Release voorbereiding
hotfix/*        ← Kritieke fixes
```

## Vereisten

- Repository moet een `develop` branch hebben (wordt automatisch aangemaakt indien niet aanwezig)
- Workflow werkt met zowel `main` als `master` als hoofdbranch
- Vereist `contents: write` en `pull-requests: write` permissions

## Aanpassingen

De workflow kan aangepast worden door:
- Branch naming conventions te wijzigen
- PR templates aan te passen
- Extra validatie stappen toe te voegen
- Notificaties te configureren

## Troubleshooting

### Merge Conflicts
Als er merge conflicts optreden tijdens synchronisatie:
1. De workflow zal falen met een duidelijke foutmelding
2. Los handmatig de conflicts op in de `develop` branch
3. Push de opgeloste wijzigingen

### Permissions
Zorg ervoor dat de repository de juiste permissions heeft:
- `Settings` → `Actions` → `General` → `Workflow permissions`
- Selecteer "Read and write permissions"

## Support

Voor vragen of problemen met deze template, neem contact op met het DevOps team.