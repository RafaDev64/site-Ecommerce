Meu E-commerce 🛒
Uma aplicação web de e-commerce simples, desenvolvida com HTML, CSS e JavaScript puro, funcionando totalmente no lado do cliente. Permite cadastro e login de usuários, administração de produtos, busca, filtro por categoria e gerenciamento de carrinho de compras, tudo em uma única página. Os dados são salvos localmente com localStorage.
✨ Funcionalidades

Login de Usuários: Acesse como administrador (credenciais: admin / 1234) ou usuário comum.
Cadastro de Usuários: Formulário com validação de CPF, e-mail, telefone e senha.
Administração de Produtos: Cadastre produtos com nome, preço, categoria e imagem (somente admin).
Busca e Filtro: Pesquise produtos por nome ou filtre por categoria.
Carrinho de Compras: Adicione, remova e finalize compras com facilidade.
Persistência Local: Todos os dados são salvos no localStorage do navegador.
Interface Responsiva: Layout otimizado para desktop e dispositivos móveis.

📂 Estrutura do Projeto

Ecommerce.html: Página principal do e-commerce.
Ecommerce.css: Estilos da interface.
Ecommerce.js: Lógica de funcionamento (validações, eventos e manipulação de dados).

🚀 Como Usar

Clone ou baixe este repositório:git clone https://github.com/seu-usuario/meu-ecommerce.git


Abra o arquivo Ecommerce.html em um navegador moderno. Recomenda-se usar um servidor local (ex.: python -m http.server ou VS Code Live Server) para evitar problemas com CORS.
Faça login como administrador (admin / 1234) para gerenciar produtos ou como usuário comum para navegar e comprar.
Os dados são salvos no localStorage e persistem até serem limpos manualmente.

🛠️ Como Redefinir os Dados

Para limpar os dados salvos, abra o console do navegador (F12), vá para a aba Application > Local Storage, e remova os dados do site. Alternativamente, use o comando:localStorage.clear();



📸 Demonstração
Exemplo visual da interface do e-commerce.
ℹ️ Observações

Este é um projeto client-side, sem backend, ideal para aprendizado ou protótipos.
As imagens dos produtos podem ser URLs ou codificadas em base64 (atenção ao limite de armazenamento do localStorage).
Para uso em produção, considere adicionar um backend para maior segurança e escalabilidade.
Testado em navegadores modernos (Chrome, Firefox, Edge). Certifique-se de usar um ambiente com suporte a localStorage.

💡 Melhorias Futuras

Validação avançada de CPF e e-mail.
Feedback visual (ex.: toasts para ações no carrinho).
Edição e exclusão de produtos no painel de admin.
Suporte a upload de imagens com validação de formato/tamanho.
Otimização de performance para listas grandes de produtos.

🤝 Contribuições
Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests com melhorias, correções ou novas funcionalidades.
