## Padrões de desenvolvimento de testes ##
 - Os documentos devem seguir o modelo BDD(exemplo a seguir), para que possamos ter uma base para a criação dos testes.
```
Funcionalidade: Visualizar menu de configuracoes
 Afim de visualizar o menu de configuracoes
 Como um Usuario  
 Eu preciso estar apto a visualizar as configuracoes do sistema

 Cenario:
  Dado que estou no menu principal
  E eu tenho configuracoes de som
  E eu tenho configuracoes de música
  E eu tenho configuracoes de controles
  Quando eu apertar o botao configuracoes
  Entao eu devo receber:
   Tela de configuracoes com os botoes:
    Som
    Musica
    Controles
```

## Padrões de desenvolvimento de código ##
 - Os padrões que adotaremos no projeto em relação aos códigos do jogo deveram seguir 'AOSP Java Code Style for Contributors', essas são as regras usadas para o desenvolvimento de sistemas voltados para Android, e estão presentes no link a seguir: [AOSP Java Code Style](https://source.android.com/source/code-style)