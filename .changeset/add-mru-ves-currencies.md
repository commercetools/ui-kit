---
'@commercetools-uikit/money-input': patch
---

Add the `MRU` (Mauritanian ouguiya) and `VES` (Venezuelan bolívar soberano) currencies to the supported currencies. Previously, parsing a money value for a project with either currency threw `Cannot read properties of undefined (reading 'fractionDigits')`.
