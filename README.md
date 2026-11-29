# Simulador Gravitacional

Um simulador interativo de gravidade newtoniana que permite explorar como a massa, a distância entre corpos e a constante gravitacional influenciam o movimento de dois objetos.

**Acesse:** https://simulador-gravitacional.pages.dev

## Sobre o projeto

O simulador representa um sistema de dois corpos que interagem por atração gravitacional. É possível ajustar os parâmetros físicos, acompanhar o deslocamento dos corpos em tempo real e observar uma representação visual do potencial gravitacional em 3D.

O projeto utiliza a mecânica newtoniana e tem finalidade educativa. A visualização 3D representa o potencial gravitacional de forma ilustrativa; ela não é uma simulação relativística do espaço-tempo.

## Funcionalidades

- Simulação gravitacional de dois corpos em 2D.
- Visualização ilustrativa do potencial gravitacional em 3D.
- Ajuste de massa, raio visual, separação inicial e constante gravitacional.
- Controle da velocidade com que o tempo da simulação avança.
- Edição dos parâmetros por controles deslizantes ou campos numéricos.
- Corpos arrastáveis diretamente na área de simulação.
- Trilhas para acompanhar as trajetórias.
- Exibição ou ocultação dos vetores.
- Controles para iniciar, pausar e reiniciar a simulação.

## Como os parâmetros influenciam o sistema

### Massa

A massa determina a intensidade da interação gravitacional. Quanto maior a massa de um corpo, maior sua contribuição para a força de atração. Para dois corpos, a intensidade da força é proporcional ao produto das massas.

### Separação

É a distância inicial entre os centros dos corpos. Quanto maior a separação, menor a força gravitacional. A força diminui com o quadrado da distância: se a distância dobra, a força fica quatro vezes menor, mantendo os demais parâmetros constantes.

### Constante gravitacional (G)

Controla a intensidade da gravidade no modelo. Aumentar esse valor torna a atração entre os corpos mais intensa; diminuir o valor enfraquece a interação.

### Raio visual

Altera somente o tamanho com que cada corpo é desenhado na tela. Esse parâmetro não modifica a massa nem a força gravitacional calculada.

### Velocidade do tempo

Controla quantos segundos simulados avançam a cada segundo real. Valores maiores aceleram a evolução visual do sistema, enquanto valores menores tornam o movimento mais lento. Esse controle altera a velocidade de reprodução, não a intensidade física da gravidade.

### Forma

Muda apenas a aparência visual dos corpos, sem interferir nos cálculos físicos.

## Modelo físico

A interação gravitacional segue a lei da gravitação universal de Newton:

\[
F = G \\frac{m_1 m_2}{r^2}
\]

Em que:

- \(F\) é a intensidade da força gravitacional;
- \(G\) é a constante gravitacional definida no simulador;
- \(m_1\) e \(m_2\) são as massas dos corpos;
- \(r\) é a distância entre os centros dos corpos.

O movimento é integrado numericamente pelo método **Velocity Verlet**, utilizado para atualizar posições e velocidades ao longo do tempo. O modelo também aplica um pequeno parâmetro de suavização na distância para manter os cálculos estáveis quando os corpos ficam muito próximos.

Os corpos começam sem velocidade inicial, permitindo observar a atração gravitacional e o deslocamento de um em direção ao outro.

## Como utilizar

1. Abra o [simulador](https://simulador-gravitacional.pages.dev).
2. Ajuste os parâmetros pelos controles deslizantes ou digite os valores nos campos numéricos.
3. Inicie a simulação para observar o movimento.
4. Use pausa e reinício para controlar a execução.
5. Alterne entre as visualizações 2D e 3D e ative os vetores quando quiser analisar melhor o sistema.

## Tecnologias

- HTML
- CSS
- JavaScript
- Cloudflare Pages para hospedagem

## Execução local

Como o projeto é estático, basta clonar o repositório e abrir o arquivo `index.html` em um navegador.

```bash
git clone https://github.com/viniciusribeiroluan/simulador-gravitacional.git
cd simulador-gravitacional
```

Depois, abra o arquivo `index.html` ou utilize uma extensão de servidor local no editor.

## Licença

Nenhuma licença foi especificada no momento.
