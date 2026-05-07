# Introdução ao framework NUXT.JS com exemplos

📘 **Aceda à documentação do curso:** [https://stahe.github.io/pt-nuxtjs-dec-2019/](https://stahe.github.io/pt-nuxtjs-dec-2019/)

---

Este documento apresenta exemplos de como utilizar o framework NUXT.JS.

O framework [Nuxt.js](https://fr.nuxtjs.org/) permitirá-nos implementar a seguinte funcionalidade:

- A primeira página da aplicação web é servida, por exemplo, por um servidor [Node.js](https://fr.nuxtjs.org/). Além disso, as restantes páginas da aplicação também estão alojadas neste mesmo servidor. São servidas quando o utilizador digita manualmente o seu URL no navegador. Estas páginas incorporam uma aplicação [Vue.js] (aproximadamente).
- Assim que a primeira página é carregada no navegador, a aplicação comporta-se como uma aplicação [Vue.js] padrão.

Em suma, a aplicação comporta-se como uma aplicação [Vue.js], exceto na primeira página e quando o utilizador digita manualmente as URLs. Nestes casos, a página é recuperada do servidor.

Quando um motor de busca solicita as diferentes páginas da aplicação, recebe as páginas do servidor. É possível que estas páginas tenham sido otimizadas para SEO (otimização para motores de busca). Numa aplicação clássica [Vue.js], o motor de busca recebe uma página com escasso valor de SEO.

## Metodologia

Os scripts do documento são comentados e a sua execução é reproduzida. Por vezes, são fornecidas explicações adicionais. O documento requer uma leitura ativa: para compreender um script, é necessário ler o seu código, os seus comentários e os resultados da sua execução.

Serge Tahé, dezembro de 2019