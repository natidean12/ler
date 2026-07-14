# 📖 Leitor de PDF com Síntese de Voz
# 📌 Sobre o projeto

Este projeto é um leitor de arquivos PDF desenvolvido em Python que combina uma interface gráfica intuitiva com recursos de leitura em voz alta. A aplicação permite selecionar documentos PDF, definir um intervalo de páginas e ouvir automaticamente todo o conteúdo utilizando síntese de voz.

O objetivo do projeto é facilitar a leitura de documentos extensos, oferecendo uma alternativa mais acessível para estudo, revisão de materiais e leitura de textos digitais.

A interface foi construída utilizando PyQt5, enquanto a extração do conteúdo dos arquivos PDF é realizada pela biblioteca PyMuPDF (fitz). A leitura em voz alta utiliza a biblioteca pyttsx3, permitindo funcionamento totalmente offline.

# ✨ Funcionalidades
Seleção de arquivos PDF.
Leitura completa do documento.
Leitura de páginas específicas.
Definição de página inicial e final.
Interface gráfica desenvolvida em PyQt5.
Conversão automática do texto em voz.
Funcionamento offline.
Compatível com diferentes documentos em formato PDF.
🛠 Tecnologias utilizadas
Python
PyQt5
PyMuPDF (fitz)
pyttsx3

# 🖥 Interface

A aplicação possui uma interface simples e objetiva para facilitar o uso.

Ela permite:

selecionar um arquivo PDF;
informar a página inicial;
informar a página final;
iniciar automaticamente a leitura em voz alta do conteúdo.


# ⚙ Como executar
Clone o repositório
git clone https://github.com/seuusuario/nome-do-repositorio.git
Instale as dependências
pip install PyQt5
pip install pymupdf
pip install pyttsx3
Execute o programa
python reader.py
📂 Estrutura do projeto
📁 PDF Reader
│
├── reader.py
├── app_icon.png
└── README.md

# 🚀 Melhorias futuras

Este projeto continuará recebendo novas funcionalidades, entre elas:

pausa e continuação da leitura;
controle de velocidade da voz;
seleção entre diferentes vozes instaladas;
barra de progresso da leitura;
indicação da página atual;
tema claro e escuro;
suporte para arrastar arquivos (Drag & Drop);
histórico de documentos abertos;
retomada automática da última página lida;
empacotamento como aplicativo executável para Windows e macOS.
# 🎯 Objetivos do projeto

Este projeto foi desenvolvido para praticar conceitos relacionados a:

desenvolvimento de aplicações desktop;
interfaces gráficas em Python;
manipulação de arquivos PDF;
síntese de voz (Text-to-Speech);
organização de projetos em Python;
desenvolvimento de soluções voltadas à acessibilidade.
