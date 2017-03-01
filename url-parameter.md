### URL parameter

|Name          |Wert                      | Default  |Bedeutung                                                                                                  |
|     :---:    |            :---:         |  :---:   |                                      :---:                                                                |
| locationId   | gültige LocationId       | 77783    | Die LocationId mit welche das CWL den Tapp laden soll.                                                    |
| tappId       | gültige TappId           | -2       | Die TappId des aufzurufenden Tapps. <fc #ff0000>Achtung:</fc> Tapp muss auf Location angelegt sein.       |
| navigation   | 1 = show, 0 = hide       | 0        | Blendet eine Navigation für die ChaynsId Tapps ein                                                        |
| accesstoken  | TobitAccessToken         | -        | Ermöglicht es beim Aufruf den Nutzer direkt einzuloggen (LocationId wird aus dem AccessToken übernommen)  |
| console      | 1 = eigene, 0 = Browser  | 0        | Überschreibt die Browser eigene Console und nutzt die CWL eigene Console                                  |
| debug        | 1 = show, 0 = hide       | 0        | Blendet die Navigation ein mit zusätlichen Icons zum wechseln zwischen Live, QA und Dev Version des CWL   |
| login        | 'dev', 'qa', 'live'      | 'live'   | Ermöglicht es die verschiedenen Versionen des Login Tapps zu laden                                    |

Fehlt beim Aufruf die LocationId oder die TappId läd das CWL neu mit den fehlenden URL Parametern und verwendet dort die default Values.