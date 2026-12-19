# Multprest Estruturas

Aplicação estática experimental, original, sem servidor e sem dependências externas. Abra o `index.html` ou utilize o [GitHub Pages](https://nomade-22.github.io/multprest-estruturas/).

## Funcionalidades v0.3
- Tesouras (meia água, duas águas, arco circular aproximado por segmentos, múltiplas águas e plana), pórticos, vigas e pilares treliçados e convencionais.
- Visualização ortográfica interativa 3D de eixos; elevação e planta.
- Análise elástica linear 2D por rigidez matricial (treliça articulada ou pórtico Euler–Bernoulli), reações, diagramas N/V/M e deslocamentos nodais.
- Biblioteca de 2.426 seções de referência, selecionadas por família, dimensão e espessura, incluindo U simples, U enrijecido, cantoneiras iguais/desiguais, tubos, W, I/H, Z, cartola, barras e perfis legados. Seções personalizadas. Propriedades brutas, idealizadas, não equivalentes a catálogo certificado de fabricante.
- Cargas permanentes, sobrecarga manual ou referência condicionada para cobertura inclinada de manutenção, cargas solares por área ou número/peso de painéis; vento com V0 informado, terreno I–V, classe A/B/C, altura, S1, S2 estimado, S3 e coeficientes informados. Ações uniformizadas no modelo plano.
- Quantitativos teóricos e corte first-fit decreasing; orçamento editável com mão de obra e logística.
- Estimativas geométricas de fundações e pressão linear simplificada de sapata com dados geotécnicos fornecidos pelo usuário.
- Projetos locais, importação/exportação JSON, CSV, DXF e GLB de linhas, impressão via navegador.

- Pilares convencionais ou treliçados em galpões de tesoura, com largura, divisões, arranjo e três seleções de perfis independentes; banzos superior/inferior e diagonais/montantes também independentes na tesoura. Pilares de tesoura analisados separadamente com reações transferidas.
- Verificações de estudo: envelope de cinco cenários de esforços e três de deslocamentos, tensão bruta, esbeltez, compressão por curva global flexional aproximada (área bruta, Euler), deslocamento nodal, terça interna biapoiada no eixo forte. Mapa de utilização, detalhes por barra e CSV. Busca de candidatos de menor massa na família, sem diminuir espessura nem aumentar relação dimensão/espessura; aplicação e recálculo com opção de desfazer.
- Referência funcional externa: [documentação técnica do eGalpão](https://egalpao.com/termos-de-uso/), [biblioteca técnica CBCA](https://cbca-acobrasil.org.br/site/biblioteca.php). Código e interface próprios.

## Validação e limites
**Não é software de dimensionamento estrutural liberado para obra.** Os cálculos de cargas não abrangem todas as disposições das normas: não há mapa automático de isopletas, determinação automática de coeficientes de pressão, zonas locais, análise espacial ou combinações normativas automáticas. Não calcula seção efetiva, resistência normativa completa, ligações, torção, segunda ordem, flambagem local/lateral, armadura executiva ou capacidade geotécnica de estacas. Pilares de galpões de tesoura são submodelos isolados: falta interação pórtico-pilar e carga direta de fachada. Terças são verificadas apenas como vigas biapoiadas no eixo forte e contraventamentos apenas geométricos. A curva compressiva de estudo usa seção bruta e Euler flexional, sem modos locais ou torsionais. Um indicador abaixo de 100% não é aprovação estrutural; faltam cisalhamento resistente, ligações e inúmeras verificações normativas. As combinações são cenários de estudo editáveis, não seleção integral da NBR 8681. Perfis têm dimensões nominais e cantos idealizados; confirme características e disponibilidade com fabricante. O motor não foi validado por profissional habilitado. Quinze testes analíticos/de consistência verificam casos simples, transferência para pilares e detecção de sobrecarga; o desenvolvimento também testou as geometrias disponíveis, equilíbrio e seleção por grupo. Testes não equivalem à conformidade normativa.

Os projetos são armazenados localmente no navegador; faça backup JSON. O código deste repositório é público; não grave dados privados de clientes no código.
