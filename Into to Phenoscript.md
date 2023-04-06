# Introduction to Phenoscript Language

## 'Hello World' in Phenoscript

```
  DATA = {
    hao-female_organism:id1 .rdfs-label 'org_Grebennikovius_basilewskyi';
  }

  TRAITS = {
    hao-female_organism:id1 > hao-radicle >> pato-yellow;
  }
}
```

A[Square Rect] -- Link text --> B((Circle))
A --> C(Round Rect)
B --> D{Rhombus}
C --> D

```mermaid
graph LR

    A(hao-female_organism:id1) -- .rdfs-label --> B(<font color=black>org_Grebennikovius_basilewskyi)
    A(hao-female_organism:id1) -- has_part --> C(hao-radicle)
    C -- bearer_of -->  D(pato-yellow)

    linkStyle default stroke:#0077be
    linkStyle 0 stroke:orange
    style B fill:orange   ;

```



linkStyle 0 stroke:orange
    style B fill:#8bc88b ;