* Download gsea from https://www.gsea-msigdb.org/gsea/index.jsp

* Choose "GSEA v4.0.3 for Windows", download and install to folder such as C:\tools\GSEA_4.0.3

* Add C:\tools\GSEA_4.0.3 into your PATH

* **REMOVE "start" from gsea-cli.bat**, the result should be look like:

```
%JAVA_CMD% -showversion --module-path=%BatchPath%\modules
```

rather than

```
start %JAVA_CMD% -showversion --module-path=%BatchPath%\modules
```

* If you are using RStudio to call GSEA, since the path has been changed, you will need to **RESTART RStudio**.