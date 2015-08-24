# Comparison of MT-ComparEval with related tools

|                              | ComparEval | EMS      | MultEval |
| :--------------------------- |:----------:|:--------:|:--------:|
| s-level 2-system comparison  | yes        | no       | no       |
| open source                  | yes        | yes      | yes      |
| system independent           | yes        | no       | yes      |
| d-level scores               | yes        | yes      | yes      |
| s-level scores               | yes        |          |          |
| statistical significance     | Bootstrap  | Bootstrap| Rand. approx. |

Comments:
* s-level = sentence-level, d-level = document-level, rand. approx. = [randomized approximation](http://www.aclweb.org/anthology/W/W05/W05-0908)

**TODO**
* add columns: Hjerson, Addicter, MT-EQuAl, PET, Asiya, iBLEU, matrix.statmt.org, asiaonline.net, kantanmt.com,...
* add rows: coloring options, n-gram statistics,...

## Document-level metrics

|                              | ComparEval | EMS      | MultEval |
| :--------------------------- |:----------:|:--------:|:--------:|
| BLEU version                 | v13a       | ?        | ?        |
| -- case in/sensitive variant | both       |          |          |
| -- tokenization included     | yes        |          | no       |
| Precision, Recall, F-Measure | yes        | no       | no       |
| Meteor                       | no         | no       | yes      |
| TER                          | no         | no       | yes      |


