# O Último Save — protótipo web

Abra `index.html` em um navegador moderno. Para compartilhar por link, publique o conteúdo desta pasta em um serviço de hospedagem estática (por exemplo, GitHub Pages, Netlify ou Cloudflare Pages).

## Controles
- Toque em Continuar para avançar os diálogos.
- Cena 4: escolha PARCERIA.
- Cena 5: repita AZUL → DOURADO → VERDE → AZUL.
- Cena 6: escolha ACOLHIMENTO.
- Os selos aparecem no inventário quando conquistados.
- Ao final, aparece a revelação de R$ 2.000,00.

## Orientação
A experiência foi desenhada para paisagem 16:9. Em retrato, o protótipo pede que o celular seja girado.

## Arquivos
- `assets/scene1.png` a `scene8.png`: artes aprovadas usadas como fundos de cena.
- `assets/*_card.png`: cards oficiais dos cinco personagens, preservados para referência na próxima etapa de integração de sprites.

## Limitação atual
Esta é a primeira estrutura jogável. As artes das cenas são imagens compostas (não camadas separadas); os cards oficiais estão incluídos como referência, mas os sprites ainda precisam ser recortados/animados e integrados individualmente. Música, efeitos sonoros, salvamento de progresso e publicação em URL ainda não foram adicionados.

## Atualização — integração visual de Ana e Gabs
- A composição aprovada foi integrada como camada de personagens na Cena 1.
- Sprites frontais transparentes de Ana e Gabs são exibidos separadamente sobre o cenário.
- Os cards originais e os pacotes extraídos dos dois personagens permanecem nos assets para referência.
- Esta integração é uma primeira camada de cena; poses laterais, costas, caminhada e expressões ainda serão conectadas nas próximas etapas.

INTEGRAÇÃO DO ELENCO — VERSÃO DE VALIDAÇÃO
- Importados sprites oficiais extraídos dos cinco cards aprovados.
- Cada personagem possui vistas frontal/laterais/costas, quadros de caminhada e expressões de referência.
- A camada de sprites é independente dos cenários originais.
- No jogo, use "Ver sprites oficiais" para ligar/desligar a prévia.
- A prévia anima os quadros de caminhada em ciclo.
- Cena 3 apresenta Matheus, Mateus e Fernanda individualmente conforme a progressão dos diálogos.
- Cena 7 e Cena 8 incluem os cinco personagens.
- Nenhuma arte de cenário foi editada ou substituída.
ESTADO: integração técnica inicial para validação; posicionamento e composição de cada cena ainda dependem de aprovação visual.

ATUALIZAÇÃO DE IMPLEMENTAÇÃO — ELENCO NAS 8 CENAS
- Camada independente de sprites adicionada ao index.html.
- Controle "Ver sprites oficiais" liga/desliga a camada de validação.
- Os sprites frontais são usados como poses estáticas de apresentação.
- Os oito quadros de caminhada foram incluídos nos assets, mas ainda não foram ativados como animação de deslocamento.
- Cena 3: Matheus, Mateus e Fernanda aparecem um de cada vez conforme os diálogos; ao final, aparecem juntos.
- Cenas 7 e 8: elenco completo.
- Todos os oito cenários originais foram mantidos sem edição.
- A integração é uma versão técnica de validação; posições e escala ainda devem ser aprovadas cena a cena.

CENA 1 — ANIMAÇÃO E EXPRESSÕES (NOVA ETAPA)
- Cenário scene1.png preservado sem qualquer alteração.
- No primeiro diálogo, Ana e Gabs ainda não aparecem.
- Ao avançar para a fala de encontro, Ana entra pela esquerda e Gabs pela direita.
- Os dois usam os oito quadros oficiais de caminhada; Gabs é espelhado horizontalmente para caminhar em direção ao centro.
- Após a entrada, ambos param em poses frontais oficiais.
- Retratos de expressão aprovados são exibidos como elementos independentes: surpresa na descoberta e determinação na fala seguinte.
- Camada dos personagens e retratos permanece separada do cenário.
- A sequência de entrada dura aproximadamente 1,2 segundo.

COMO VALIDAR A CENA 1
1. Extraia o ZIP em uma pasta.
2. Abra index.html em um navegador moderno.
3. Coloque o celular na horizontal.
4. Toque em "INICIAR A AVENTURA".
5. Leia a primeira fala do narrador: Ana e Gabs ainda não aparecem.
6. Toque em "Continuar": Ana entra pela esquerda e Gabs pela direita.
7. Aguarde os oito quadros da caminhada (aprox. 1,2 s).
8. Após a entrada, os sprites frontais ficam parados com retratos de surpresa.
9. Após alguns segundos, os retratos mudam para determinação.
10. O botão "Ocultar sprites" pode esconder a camada para comparar o cenário sem alterações.

NOTAS
- A cena original continua sendo assets/scene1.png e não foi editada.
- A caminhada usa os oito arquivos oficiais de cada personagem, quadro a quadro.
- As expressões são retratos aprovados separados do corpo do sprite; não substituem nem redesenham o rosto do sprite frontal.
- A validação foi feita por inspeção dos assets e verificação sintática do JavaScript (node --check). A experiência deve ser testada também em navegador/celular antes de ser considerada final.

CORREÇÃO DE ANIMAÇÃO — CENA 1
- Entrada automática 1,4 s após abertura; Continuar pode antecipar.
- Movimento lateral por CSS keyframes e quadros alternados por JavaScript.
- Os 16 quadros (8 Ana + 8 Gabs) são pré-carregados.
- Cenário scene1.png preservado.
