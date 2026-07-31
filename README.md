# Biocompuestos Lignocelulósicos de Cáscara de Girasol

**Especificación técnica** - desarrollo de materiales poliméricos reforzados con pericarpo de girasol (*Helianthus annuus*) como alternativa sustentable a la madera convencional.

---

## 1. Diagrama del Proceso

```mermaid
graph TD
    A["Biomasa Cruda<br/>Pericarpo de H. annuus"] --> B["Caracterización<br/>Fisicoquímica"]
    B --> B1["Fracción Lignina<br/>/ Celulosa"]
    B --> B2["Control Higrométrico<br/>y Micro-Trituración"]

    A --> C["Pipeline<br/>Mecanoquímico"]
    C --> C1["Tamizado y<br/>Reducción Granulométrica"]
    C --> C2["Inyección de<br/>Matriz Aglomerante"]
    B1 -.parámetros.-> C2
    B2 -.parámetros.-> C1

    C1 & C2 --> T{"¿Tratamiento<br/>hidrofugante?"}
    T -->|"Sí: acetilación<br/>/ cera emulsión"| T1["Modificación<br/>Superficial -OH"]
    T -->|No| D
    T1 --> D["Termocompresión<br/>Uniaxial"]

    D --> D1["Rampa Térmica<br/>de Curado"]
    D1 --> D2["Reticulación y<br/>Entrelazamiento"]
    D2 --> E["Biocompuesto<br/>Termo-Rígido"]

    E --> Q{"Control de Calidad<br/>MOR / MOE / TS / HS"}
    Q -->|Aprobado| F1["Diseño<br/>Industrial"]
    Q -->|Aprobado| F2["Revestimiento<br/>Termoacústico"]
    Q -.reproceso.-> C

    classDef center fill:#5C3A21,stroke:#3E2712,stroke-width:1.5px,color:#fff
    classDef petal fill:#F6C90E,stroke:#B8860B,stroke-width:1.5px,color:#3E2712
    classDef petalLight fill:#FCE083,stroke:#B8860B,stroke-width:1px,color:#3E2712
    classDef decision fill:#F2A03D,stroke:#8C5A12,stroke-width:2px,color:#3E2712
    classDef core fill:#E8A400,stroke:#8C5A12,stroke-width:2px,color:#2A1B00
    classDef leaf fill:#4F7942,stroke:#2E4A26,stroke-width:2px,color:#fff
    classDef leafLight fill:#7FA653,stroke:#2E4A26,stroke-width:1.5px,color:#1C2E12

    class A center
    class B,C petal
    class B1,B2,C1,C2 petalLight
    class T,T1,Q decision
    class D,D1,D2 core
    class E,F1,F2 leaf
```

---

## 2. Biomasa: Origen y Composición

**Logística.** El pericarpo proviene del descascarado mecánico previo a la extracción de aceite (*oilseed crushing*), con humedad controlada de fábrica (8–10%) y densidad aparente de 100–140 kg/m³ - a diferencia del rastrojo de cosecha, disperso y de humedad variable. 

**Composición.** La fracción varía según genética y proceso de descascarado, pero los estudios reportan consistentemente un rango de celulosa 27–34%, hemicelulosa 27–29%, lignina 24–30% y extractivos 9–13% [1, 2]. La lignina actúa como plastificante natural bajo presión/temperatura, favoreciendo la adhesión interfacial sin aporte externo.

---

## 3. Proceso de Termocompresión

| Etapa | Función |
|---|---|
| Acondicionamiento | Molienda + tamizado; control de humedad para evitar cavidades de vapor |
| Humectación | Mezclado con matriz aglomerante termoestable |
| Prensado uniaxial | Presión hidráulica + rampa térmica → polimerización y consolidación |

---

## 4. Comportamiento Mecánico

- **Isotropía en el plano** (x,y), a diferencia de la madera ortotrópica.
- **Maquinabilidad**: baja sílice frente a otros residuos de cereal (arroz) → herramientas de carburo estándar sin desgaste prematuro.
- **Screw holding / MOR / MOE**: paneles 100% cáscara de girasol alcanzan valores comparables a tableros comerciales EN-312 en densidades de 650–800 kg/m³, variando según el tipo de adhesivo (UF, PF, MUF, pMDI) [1].
- **Geometría de partícula y estabilidad dimensional**: la configuración en tres capas (finas en cara, gruesas en núcleo) reduce la absorción de agua y el hinchazón frente a paneles monocapa de un mismo lote de cáscara [3].

---

## 5. Panelería Termoacústica

La porosidad parenquimática retiene aire estanco, bajando la conductividad térmica ($\lambda \approx 0.06$–$0.09$ W/m·K) y disipando energía acústica por fricción viscoelástica en frecuencias medias-altas. La revisión de cáscara de girasol como material compuesto confirma esta doble función termoacústica y su combinación con otras matrices para revestimiento [4].

---

## 6. Estado del Arte

### 6.1 Precedentes comerciales
**Dakota Burl** (Environ Biocomposites, EE. UU., ~2000–2010): pionero en tableros decorativos de cáscara de girasol con resina de base soja / MDI, sin solventes VOC; validó el prensado industrial pero con costo elevado de resina por la baja reactividad superficial del pericarpo [5, 6].

### 6.2 Tableros aglomerados 100% cáscara
Estudios con paneles fabricados enteramente con cáscara de girasol confirman que, ajustando densidad (600–720 kg/m³) y tipo/dosis de adhesivo (UF, PF, MUF o pMDI), es posible acercarse a los estándares EN-312 de tableros comerciales en MOE, MOR y resistencia a la extracción de tornillos [1]. La configuración por capas (partícula fina en cara, gruesa en núcleo) mejora además la estabilidad dimensional frente al diseño monocapa [3].

### 6.3 Matrices termoplásticas y compuestos de inyección
Más allá de resinas termoestables, la cáscara molida se ha incorporado como carga en PP, PE, PS, PETG y PLA, con el contacto físico entre partículas como factor limitante del módulo del compuesto [8]; en PHBV, cargas de hasta 45% en peso elevan el módulo de tracción de 2,6 a ~4,5 GPa y reducen fuertemente la contracción de proceso, a costa de menor elongación a rotura [7]. Esta vía abre además una posibilidad de reciclado post-consumo del propio biocompuesto.

---

## 7. Impacto Ambiental

- Revalorización de un pasivo hoy incinerado o acumulado sin valor.
- Inmovilización mecánica del carbono captado por la planta durante la vida útil del panel.
- Reducción de presión sobre bosques nativos.

---

## Referencias

1. Zeleniuc, O. et al. (2019). *Influence of adhesive type and content on the properties of particleboard made from sunflower husks.* BioResources 14(3), 7316–7331.
2. Popescu, C.-M. et al. (2013). Composición estructural de cáscara de girasol, citado en [1].
3. Fotin, A. N., Cosereanu, C. et al. (2014). *Effect of particle size and geometry on the performance of single-layer and three-layer particleboard made from sunflower seed husks.* BioResources 9(4), 7284–7297.
4. *Sunflower Seed Hulls as a Sustainable Material in the Composites Industry: An Overview* (2026). ResearchGate.
5. Dakota Burl - Grokipedia (2026). https://grokipedia.com/page/dakota_burl
6. Dakota Burl - Wikipedia. https://en.wikipedia.org/wiki/Dakota_Burl
7. Janowski, G. et al. (2026). *The Influence of Sunflower Seed Hull Content on the Mechanical, Thermal, and Functional Properties of PHBV-Based Biocomposites.* Materials 19(2), 268. https://doi.org/10.3390/ma19020268
8. *The Role of Interfacial Adhesion in Polymer Composites Engineered from Lignocellulosic Agricultural Waste* (sunflower husk en PP/PE/PS/PETG/PLA). PMC8473458. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8473458/
