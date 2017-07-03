Hi,
I am trying to include Allure report in our organization's customized framework but I am getting issue like below:

[INFO] --- maven-site-plugin:3.3:site (default-site) @ mtaf-regression ---
[INFO] configuring report plugin org.apache.maven.plugins:maven-jxr-plugin:2.2
[INFO] configuring report plugin ru.yandex.qatools.allure:allure-maven-plugin:2.5
[INFO] Parent project loaded from repository: com.mastercard.quality.engineering:mtaf-master-parent:pom:17.1.2.1-SNAPSHOT
[INFO] Parent project loaded from repository: com.mastercard.fusion.application:parent:pom:1.0
[WARNING] Unable to find a URL to the parent project. The parent menu will NOT be added.
[INFO] Relativizing decoration links with respect to project URL: http://fusion.mastercard.com/mtaf-master-parent/mtaf-regression/
[INFO] Rendering site with org.apache.maven.skins:maven-default-skin:jar:1.0 skin.
[INFO] Skipped "Allure" report, file "allure-maven-plugin.html" already exists for the English version.
[INFO] Skipped "Allure" report, file "allure-maven-plugin.html" already exists for the English version.
[INFO] Generating "Test Source Xref" report    --- maven-jxr-plugin:2.2
[INFO] Generating "Source Xref" report    --- maven-jxr-plugin:2.2
[INFO] Generating "Allure" report    --- allure-maven-plugin:2.5
[INFO] Generate Allure report (aggregate) with version 1.4.23
[INFO] Generate Allure report to /target/site/allure-report
[WARNING] Results directory for module mtaf-regression not found.
[WARNING] Allure report was skipped because there is no results directories found.
[INFO] Parent project loaded from repository: com.mastercard.quality.engineering:mtaf-master-parent:pom:17.1.2.1-SNAPSHOT
[INFO] Parent project loaded from repository: com.mastercard.fusion.application:parent:pom:1.0
[WARNING] Unable to find a URL to the parent project. The parent menu will NOT be added.
[INFO] Relativizing decoration links with respect to project URL: http://fusion.mastercard.com/mtaf-master-parent/mtaf-regression//es
[INFO] Rendering site with org.apache.maven.skins:maven-default-skin:jar:1.0 skin.
[INFO] Generating "Test Source Xref" report    --- maven-jxr-plugin:2.2
[INFO] Generating "Source Xref" report    --- maven-jxr-plugin:2.2
[INFO] Generating "Allure" report    --- allure-maven-plugin:2.5
[INFO] Generate Allure report (aggregate) with version 1.4.23
[INFO] Generate Allure report to /target/site/allure-report
[WARNING] Results directory for module mtaf-regression not found.
[WARNING] Allure report was skipped because there is no results directories found.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:04 min
[INFO] Finished at: 2017-07-03T19:31:32+05:30
[INFO] Final Memory: 75M/568M 
