### Website's browser compatibility
| OS Version | Chrome | Firefox | Microsoft Edge | Safari | Opera |
| --- | --- | --- | --- | --- |  --- |
| Linux Ubuntu 18.04 LTS | 87.0.4280.88 | 84.0 | n/a | n/a | not tested |
| MacOS	High Sierra | 88.0.4324.182 | 85.0.2 | 87.0.664.60 | 14.0.1 | 73.0.3856.284 |
| Windows 10 | 87.0.4280.88 | 84.0 | 87.0.664.60 | n/a | not tested |

Note that IE11 and Safari 9 are supported only with polyfill, while IE9 / IE10 are not supported.

```diff
- Continuous update -
Please be aware that the data repository and interface are undergoing continuous improvements and new data ingestion. 
Therefore the documentation hereby provided may at times provide outdated information, counts, or figures. 
We apologize in advance for such misalignments, which in any case should not compromise the clarity of this introductory guide.
```
```diff
- Careful use for performances -
For Mode 3 (USE IEDV EPITOPES WITH VARIANT COUNTS), 
we discourage using the mode "USE IEDB EPITOPES WITH VARIANT COUNTS" with very big sets of sequences.
For optimal functioning of EpiViruSurf, we suggest selecting on the order of thousands of sequences; 
please use metadata filters accordingly. If the set is bigger, expect a slowdown!
Beware that our system is optimized for checking the selected sequences on top of a limited number 
of epitopes (e.g., thousands of sequences over tens of epitopes)
```