# Markdown Hints
[[Home]]

**Contents**
- [1. Links](#1-links)

## 1. Links
- To reference a wiki document from a wiki document: `[[{Link Description}|{Wiki Filename}]]`
  - e.g. `[[Home|Home]]`, `[[Modules|Home#3-modules]]`, `[[Common|Common Module]]`, `[[Angular|Angular Architecture Feature]]`, `[[Sales Order|Sales Order Feature]]`
- To reference a GitHub Issue from a wiki document: `[#{IssueNumber}](../issues/{IssueNumber})`
  - e.g. `[#1234](../issues/1234)`, `[#1235](../issues/1235)`, `[#1236](../issues/1236)`
- To reference a wiki document from a GitHub Issue: `[{Link Description}](../wiki/{Wiki Filename})`
  - Spaces in the filename must be converted to a dash
  - e.g. `[Wiki Home](../wiki)`, `[Common Module](../wiki/Common-Module)`, `[Sales Order Feature](../wiki/Sales-Order-Feature)`


[[resources/logo1.png]]
[[resources/logo2.png]]
[[/resources/logo1.png]]
[[/resources/logo2.png]]
![[resources/logo1.png]]
![[resources/logo2.png]]
![[/resources/logo1.png]]
![[/resources/logo2.png]]
