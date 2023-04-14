# Introduction to Phenoscript Language

## 'Hello World' in Phenoscript


  <!-- <img align="left" src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" width="200" title="Helictopleurus sicardi"> -->

<!-- <div style="display: flex; align-items: center;">
    <img align="left" src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" width="300" title="Helictopleurus sicardi">
    <p style="margin-left: 20px;">Let's describe some traits of this dung beetle species <a href="https://www.gbif.org/species/9555912"><i>Helictopleurus sicardi</i>.</p>
</div> -->

<a href="https://www.gbif.org/species/9555912"><img src="https://raw.githubusercontent.com/sergeitarasov/PhenoScript/main/examples/img/H_sicardi.jpg" alt="Helictopleurus sicardi" title="Helictopleurus sicardi" width="300" /></a>
<p><i>Helictopleurus sicardi</i>. Let's describe some traits of this dung beetle species.</p>




```
  DATA = {
    hao-female_organism:id1 .rdfs-label 'org_Grebennikovius_basilewskyi';
  }

  TRAITS = {
    hao-female_organism:id1 > hao-radicle >> pato-yellow;
  }
}
```



```mermaid
graph LR

    A(hao-female_organism:id1) -- .rdfs-label --> B(<font color=black>org_Grebennikovius_basilewskyi)
    A(hao-female_organism:id1) -- .has_part --> C(hao-radicle)
    C -- .bearer_of -->  D(pato-yellow)

    linkStyle default stroke:#0077be
    linkStyle 0 stroke:orange
    style B fill:orange   ;

```



