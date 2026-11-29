# Padocafé

Site de uma padaria artesanal de bairro, com cardápio, horários e um aviso quando o pão sai do forno.

🌐 **Site:** [https://padocafe-murex.vercel.app/](https://padocafe-murex.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Padocafe](https://github.com/JorgeRamalho/Padocafe)

## Sobre

A Padocafé apresenta a padaria para quem mora no bairro e quer pão fresco, doces e café sem complicação. A página reúne os destaques da casa, o cardápio, a história, o endereço e os horários, e oferece o Alerta de Pão para quem quer ser avisado de uma nova fornada.

## Funcionalidades

- Carrossel de abertura com quatro destaques, botões, indicadores e troca automática
- Menu que se adapta ao celular e fecha ao escolher uma seção
- Destaques da casa: pão de fermentação natural, croissant, bolo do dia e café
- Cardápio por categorias: pães, café, cafeteria, salgados, bolos, tortas, sucos e doces
- História da padaria com os horários em que o pão sai do forno
- Alerta de Pão: a pessoa informa o nome e abre o WhatsApp ou o SMS com a mensagem pronta
- Endereço em Curitiba, horários de funcionamento e depoimento de cliente
- Contato por telefone, e-mail e WhatsApp, com botão flutuante
- Atalho para ir direto ao conteúdo e ano atual no rodapé

## Tecnologias

- HTML, CSS e JavaScript, sem bibliotecas externas
- Google Fonts (Fraunces, Source Sans 3 e Caveat)
- SVG no logotipo, no ícone do navegador e no desenho do forno

## Como executar

O projeto é um site estático. Não há `package.json` nem dependências para instalar.

```bash
git clone https://github.com/JorgeRamalho/Padocafe.git
cd Padocafe
```

Abra o arquivo `index.html` no navegador.

Para ver o site por um servidor local:

```bash
python3 -m http.server 8000
```

O site abre em `http://localhost:8000`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página do site |
| `css/styles.css` | Estilos visuais |
| `js/main.js` | Menu, carrossel, Alerta de Pão e ano do rodapé |
| `images/` | Fotos, logotipo e ícones |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
