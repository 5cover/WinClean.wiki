# Scripts

### Qu'est-ce qu'un script ?

Les scripts sont des extraits individuels et interchangeables de code de script Batch, PowerShell ou Regedit associés à des métadonnées. Ils peuvent être exécutés pour nettoyer, optimiser ou maintenir le système de manière simple et unique.

Les scripts peuvent être sélectionnés pour être exécutés à partir de l'interface de WinClean.

### Stockage

Le code de script et les métadonnées sont stockés dans des fichiers XML. WinClean les déséralise. Voici la structure XML attendue :
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Script>
  <Name>EnglishName</Name>
  <Name xml:lang="fr">FrenchName</Name>
  <Description>EnglishDescription</Description>
  <Description xml:lang="fr">FrenchDescription</Description>
  <Category>Maintenance/Debloat/Customization</Category>
  <Recommended>Yes/No/Limited</Recommended>
  <Host>Cmd/PowerShell/Regedit</Host>
  <Impact>Ergonomics/Free storage space/Memory usage/Network usage/Privacy/Performance/Shutdown time/Startup time/Storage speed/Visuals</Impact>
  <Code>Code</Code>
</Script>
```

L'encodage de fichier attendu est ``UTF-8``.



