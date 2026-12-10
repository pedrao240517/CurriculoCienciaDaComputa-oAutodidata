# Fundamentos de Computação Gráfica (INF/UFRGS — Prof. Eduardo S. L. Gastal)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Álgebra Linear, Cálculo Vetorial/Analítico, Geometria e Programação
- **Referência Oficial:** [Fundamentos de Computação Gráfica — Prof. Eduardo S. L. Gastal (YouTube)](https://www.youtube.com/watch?v=AVSAesOiKYY&list=PLE51fUFkeIwLXwe4rvG4EMgw7zgjP-tDx)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos matemáticos, geométricos e algorítmicos da geração e manipulação de imagens digitais em 2D e 3D, abrangendo pipeline gráfico, sistemas de coordenadas e transformações geométricas, projeções e visualização em câmera virtual, rasterização/curvas e superfícies, modelos de iluminação e sombreamento, mapeamento de texturas e visibilidade/z-buffer.

### Cronograma da Disciplina (Tópicos Principais)
1. **Introdução à Computação Gráfica e Pipeline Gráfico:** Aplicações da computação gráfica, dispositivos e representação de imagens, estágios do *pipeline* gráfico tradicional e programável (*shaders*).
2. **Matemática e Transformações Geométricas (2D e 3D):** Vetores, matrizes, coordenadas homogêneas, translação, rotação, escala, cisalhamento e composição/hierarquia de transformações (cenas articuladas).
3. **Câmera Virtual e Projeções:** Sistemas de coordenadas (local, mundo, câmera/visão, recorte e tela), projeções ortográfica e perspectiva, *frustum* de visualização e recorte (*clipping*).
4. **Rasterização, Curvas e Modelagem Geométrica:** Rasterização de primitivas (retas, triângulos, interpolação de atributos), malhas poligonais e curvas/superfícies paramétricas.
5. **Iluminação, Sombreamento e Texturas:** Modelos locais de iluminação (ambiente, difusa/Lambert, especular/Phong/Blinn-Phong), sombreamento (*flat*, Gouraud, Phong), coordenadas UV, filtragem e mapeamento de texturas (*bump/normal mapping*).
6. **Visibilidade e Renderização:** Remoção de superfícies ocultas, teste de profundidade (*Z-buffer*), *anti-aliasing* e noções de *ray tracing* e iluminação global.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Fundamentos de Computação Gráfica — Prof. Eduardo S. L. Gastal (YouTube)](https://www.youtube.com/watch?v=AVSAesOiKYY&list=PLE51fUFkeIwLXwe4rvG4EMgw7zgjP-tDx)
- [ ] **Leitura Complementar 1:** *Fundamentals of Computer Graphics* — Steve Marschner & Peter Shirley *(CRC Press)*
- [ ] **Leitura Complementar 2:** *Computer Graphics: Principles and Practice* — John F. Hughes et al. *(Addison-Wesley)*
- [ ] **Leitura Complementar 3:** *Sistemas de Computação Gráfica* — William Ribelles / *Introdução à Computação Gráfica* *(referências clássicas em português)*

---

## 📝 Anotações & Resumos
- [01 - Introdução à Computação Gráfica e Pipeline Gráfico](./anotacoes/01-introducao-pipeline-grafico.md)
- [02 - Transformações Geométricas 2D/3D e Coordenadas Homogêneas](./anotacoes/02-transformacoes-coordenadas-homogeneas.md)
- [03 - Câmera Virtual, Projeções Ortográfica e Perspectiva](./anotacoes/03-camera-projecoes-recorte.md)
- [04 - Rasterização, Curvas e Modelagem de Malhas](./anotacoes/04-rasterizacao-modelagem.md)
- [05 - Modelos de Iluminação, Sombreamento e Texturas](./anotacoes/05-iluminacao-sombreamento-texturas.md)
- [06 - Visibilidade, Z-Buffer e Noções de Ray Tracing](./anotacoes/06-visibilidade-zbuffer-raytracing.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Transformações e Coordenadas Homogêneas):** Construção de matrizes 2D/3D, composição não comutativa de transformações e hierarquias de cena (`./exercicios/lista-01-transformacoes-coordenadas/`)
- [ ] **Lista 02 (Câmera, Projeções e Recorte):** Mudança de espaço de coordenadas, matrizes de projeção ortográfica/perspectiva e recorte de primitivas (`./exercicios/lista-02-camera-projecoes/`)
- [ ] **Lista 03 (Rasterização e Curvas):** Coordenadas baricêntricas, interpolação de cores/normais e avaliação de curvas/superfícies (`./exercicios/lista-03-rasterizacao-curvas/`)
- [ ] **Lista 04 (Iluminação, Texturas e Visibilidade):** Cálculo de iluminação local, mapeamento UV e resolução de oclusão com *Z-buffer* (`./exercicios/lista-04-iluminacao-texturas-visibilidade/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Introdução, Pipeline Gráfico, Transformações 2D/3D, Coordenadas Homogêneas, Câmera e Projeções | `--/--/----` | `-` | `./provas/p1-pipeline-transformacoes-projecoes.md` |
| Prova 2 (P2) | Rasterização, Modelagem Geométrica, Iluminação/Sombreamento, Texturas e Visibilidade | `--/--/----` | `-` | `./provas/p2-rasterizacao-iluminacao-visibilidade.md` |

---

## 💻 Projetos Práticos
- [ ] **Renderizador 2D/3D ou Cena Interativa com Transformações e Iluminação:** Implementar transformações geométricas, câmera/projeção e rasterização ou renderização com iluminação e texturas para visualizar e inspecionar modelos geométricos (`./projetos/fundamentos-de-computacao-grafica/`).
