# Scripts

### What are scripts?

Scripts are individual, interchangeable snippets of Batch, PowerShell or Regedit script code associated with metadata. They can be executed to debloat, optimize or maintain the system in a simple and unique way.

Scripts can be scheduled for execution from WinClean's interface.

### Storage

Script code and metadata are stored in XML files. WinClean deseralizes them. Here's the expected XML structure:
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

The expected encoding is `UTF-8`.
The expected value of the ``xml:lang`` attribute is a BCP-47 language tag.



