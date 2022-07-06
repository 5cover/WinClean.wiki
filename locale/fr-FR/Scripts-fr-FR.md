# Scripts

### Qu'est-ce qu'un script ?

Les scripts sont des extraits individuels et interchangeables de code de script Batch, PowerShell ou Regedit associés à des métadonnées. Ils peuvent être exécutés pour nettoyer, optimiser ou maintenir le système de manière simple et unique.

Les scripts peuvent être sélectionnés pour être exécutés à partir de l'interface de WinClean.

### Stockage

Le code de script et les métadonnées sont stockés dans des fichiers XML. WinClean les déséralise. Voici la structure XML attendue :
```xml
<?xml version="1.0"?>
<Script>
  <Name>
    <lcid127>EnglishName</lcid127>
	<lcid12>FrenchName</lcid12>
  </Name>
  <Description>
    <lcid127>EnglishDescription</lcid127>
	<lcid12>FrenchDescription</lcid12>
  </Description>
  <!-- Choose one -->
  <Advised>Yes/No/Limited</Advised>
  <!-- Choose one -->
  <Host>Cmd/PowerShell/Regedit</Host>
  <!-- Choose one -->
  <Impact>Ergonomics/FreeStorageSpace/MemoryUsage/NetworkUsage/Privacy/Performance/ShutdownTime/StartupTime/StorageSpeed/Visuals</Impact>
  <Code>Code</Code>
</Script>
```

L'encodage de fichier attendu est ``UTF-8``.



