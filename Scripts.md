# Scripts

### What are scripts?

Scripts are individual, interchangeable snippets of Batch, PowerShell or Regedit script code associated with metadata. They can be executed to debloat, optimize or maintain the system in a simple and unique way.

Scripts can be scheduled for execution from WinClean's interface.

### Storage

Script code and metadata are stored in XML files. WinClean deseralizes them. Here's the expected XML structure:
```xml
<?xml version="1.0"?>
<Script>
  <Name>
    <lcid127>EnglishName</lcid127>
  </Name>
  <Description>
    <lcid127>EnglishDescription</lcid127>
  </Description>
  <!-- Choose one -->
  <Advised>Yes/No/Limited</Advised>
  <!-- Choose one -->
  <Extension>.cmd/.bat/.reg/.ps1</Extension>
  <!-- Choose one -->
  <Impact>Ergonomics/FreeStorageSpace/MemoryUsage/NetworkUsage/Privacy/Performance/ShutdownTime/StartupTime/StorageSpeed/Visuals</Impact>
  <Code>Code</Code>
</Script>
```

The expected encoding is `UTF-8`.



