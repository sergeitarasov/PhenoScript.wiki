# Introduction to Phenoscript Language

## 'Hello World' in Phenoscript


  <!-- <img align="left" src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" width="200" title="Helictopleurus sicardi"> -->


<a href="https://www.gbif.org/species/9555912"><img src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" alt="Helictopleurus sicardi" title="Helictopleurus sicardi" width="300" /></a>

Let's describe some traits of a dung beetle species from the Figure above. It is a male phenotype of [_Helictopleurus sicardi_](https://www.gbif.org/species/9555912) that occurs in Madagascar.




```
OTU = {
  DATA = {
    hao-male_organism:id-1 .rdfs-label 'Helictopleurus sicardi';
  }

  TRAITS = {
    hao-male_organism:id-1 > hao-radicle >> pato-yellow;
  }
}
```



```mermaid
graph LR

    A(hao-male_organism:id1) -- .rdfs-label --> B(<font color=black>Helictopleurus sicardi)
    A(hao-male_organism:id1) -- .has_part --> C(hao-radicle)
    C -- .bearer_of -->  D(pato-yellow)

    linkStyle default stroke:#0077be
    linkStyle 0 stroke:orange
    style B fill:orange   ;

```



