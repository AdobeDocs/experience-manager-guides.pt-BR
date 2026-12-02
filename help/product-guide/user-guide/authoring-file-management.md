---
title: Gerenciar arquivos e pastas
description: Saiba como gerenciar arquivos e pastas no AEM Guides. Copie e cole, arraste e solte, exclua, mova arquivos e pastas em massa e pesquise conteúdo DITA.
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 042d1c46026ea8994a2b639f64b1dc2bde344cd4
workflow-type: tm+mt
source-wordcount: '3550'
ht-degree: 0%
---
# Gerenciar arquivos e pastas {#id2116G0L08XA}

Esta seção explica como o Adobe Experience Manager Guides lida com as operações básicas de arquivo, como copiar, colar, arrastar e soltar e excluir arquivos. Os seguintes cenários são possíveis:

## Copiar e colar arquivos

**Se o arquivo tiver nome de arquivo legível por humanos**

- *Se o arquivo com o mesmo nome não existir na pasta de destino*: uma nova cópia do arquivo será criada e uma UUID também será atribuída a ela. Aqui, o nome do arquivo é igual ao nome original.
- *Se o arquivo com o mesmo nome já existir na pasta de destino*: uma nova cópia do arquivo é criada com um sufixo \(como filename0.extension\). Uma UUID também é atribuída ao arquivo recém-criado.


**Se o nome do arquivo for baseado em um padrão UUID**

- *Se o arquivo com o mesmo nome não existir na pasta de destino*: uma nova cópia do arquivo será criada e uma nova UUID também será atribuída a ele no novo local. Aqui, o nome do arquivo é igual ao UUID.
- *Se o arquivo com o mesmo nome já existir na pasta de destino*: uma nova cópia do arquivo será criada e uma nova UUID também será atribuída a ele. O nome do arquivo é igual ao UUID.

## Copiar e colar pastas

**Copiar e colar a pasta no mesmo local**

- *A pasta tem arquivos com nomes de arquivo legíveis por humanos*: uma nova cópia da pasta é criada com um sufixo \(como foldername0\). Uma nova UUID também é atribuída aos arquivos dentro da pasta. No entanto, não há alteração nos nomes dos arquivos.

- *A pasta tem arquivos com nomes de arquivo baseados em um padrão UUID*: uma nova cópia da pasta é criada com um sufixo \(como nome_da_pasta0\). Um novo UUID também é atribuído a todos os arquivos na nova pasta. Os nomes dos arquivos também são alterados; os nomes dos arquivos são iguais aos da nova UUID.


**Copiar e colar pasta em local diferente**

- *A pasta tem arquivos com nomes de arquivo legíveis por humanos*: uma nova cópia da pasta é criada e uma nova UUID também é atribuída a todos os arquivos dentro da pasta no novo local. Aqui, não há alteração na pasta ou nos nomes dos arquivos.

- *A pasta tem arquivos com nomes de arquivo baseados em um padrão UUID*: uma nova cópia da pasta é criada com o mesmo nome da pasta original. Um novo UUID também é atribuído a todos os arquivos na nova pasta. Os nomes dos arquivos também são alterados; os nomes dos arquivos são iguais aos da nova UUID.

**Mensagem e notificação de êxito**

A operação de copiar e colar de pastas na interface do usuário do Assets é executada de forma assíncrona em segundo plano, permitindo que você continue trabalhando enquanto o sistema processa a solicitação. Uma mensagem pop-up é exibida para indicar que o processo foi iniciado.

![](images/copy-folders-success-popup.png){width="350"}

Quando a operação for concluída, uma notificação de sucesso ou falha será acionada para indicar se a operação foi bem-sucedida ou falhou.

![](images/copy-folders-success-notification.png){width="650"}


## Arrastar e soltar arquivos

**Arrastar e soltar com nomes de arquivo legíveis por humanos**

- *Arrastar e soltar no mesmo local*: você tem as opções de **Substituir Arquivo Existente\(s\)**, **Manter Arquivo(s\)**.

  ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

  Se você escolher a opção **Substituir arquivo existente\(s\)**, o arquivo que está sendo carregado substituirá a versão em execução atual do arquivo existente no local original. A UUID não é criada ou alterada.

  Se você escolher a opção **Manter ambos os arquivos\(s\)**, uma nova cópia do arquivo será criada com um sufixo \(como nomedoarquivo0.extensão\). Uma nova UUID também é atribuída ao arquivo recém-copiado.

  >[!NOTE]
  >
  >A <i>Observação: uma nova versão será criada para o arquivo carregado.</i> A mensagem é exibida quando o administrador habilita o recurso **Criar nova versão para arquivo carregado (create.ver.new.content)**. Quando esse recurso é ativado, uma nova versão é criada para o arquivo carregado. Para obter mais informações, consulte a seção [Criar nova versão para arquivo carregado](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) no artigo Gerenciamento de versão.


  Se outro usuário já tiver feito check-out de um arquivo para edição e você tentar fazer upload e substituir o arquivo existente, ocorrerá uma falha e um erro será exibido.

  >[!NOTE]
  >
  >O recurso **Substituir Arquivo com Check-out na Carregamento** deve ser desabilitado pelo administrador. Se esse recurso estiver ativado, é possível substituir arquivos com check-out. Se o recurso não estiver ativado, um arquivo com check-out não poderá ser substituído. Para obter mais detalhes, consulte [Substituir arquivo com check-out na seção Carregar](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload) no artigo Gerenciamento de versão.


- *Arrastar e soltar arquivos em um local diferente*: uma nova cópia do arquivo é criada e uma nova UUID também é atribuída a ela no novo local. Aqui, o nome do arquivo é igual ao nome original.


**Arrastar e soltar com nomes de arquivo baseados em um padrão UUID**

*Arraste e solte o arquivo no mesmo local*: você tem as opções de **Substituir arquivo existente\(s\)**.

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

Quando o arquivo é substituído, não há alteração no nome do arquivo ou em sua UUID.

>A <i>Observação: uma nova versão será criada para o arquivo carregado.</i> A mensagem é exibida quando o administrador habilita o recurso **Criar nova versão para arquivo carregado (create.ver.new.content)**. Quando esse recurso é ativado, uma nova versão é criada para o arquivo carregado. Para obter mais informações, consulte a seção [Criar nova versão para arquivo carregado](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) no artigo Gerenciamento de versão.


*Arrastar e soltar arquivo em local diferente*: você tem as opções de **Substituir Arquivo Existente\(s\)**, **Mover Arquivo\(s\) para Novo Local**.

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

Se você escolher a opção **Substituir arquivo existente\(s\)**, o arquivo que está sendo carregado substituirá o arquivo existente no local original. A UUID não é criada ou alterada.

Se você escolher a opção **Mover Arquivo\(s\) para Novo Local**, o arquivo existente será movido para o local atual e será substituído pelo arquivo que está sendo carregado. Mover um arquivo para o novo local não interrompe nenhuma referência existente do ou para o arquivo.

>A <i>Observação: uma nova versão será criada para o arquivo carregado.</i> A mensagem é exibida quando o administrador habilita o recurso **Criar nova versão para arquivo carregado (create.ver.new.content)**. Quando esse recurso é ativado, uma nova versão é criada para o arquivo carregado. Para obter mais informações, consulte a seção [Criar nova versão para arquivo carregado](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) no artigo Gerenciamento de versão.

## Mover arquivos em massa {#move-files-bulk}

O Experience Manager Guides vem com a ferramenta Mover em massa que ajuda o administrador a mover uma pasta com um grande número de arquivos de um local para outro. Essa ferramenta pode mover facilmente arquivos de uma ou mais pastas para uma pasta diferente no repositório do Adobe Experience Manager. Um dos principais recursos dessa ferramenta é que ela não apenas move um grande número de arquivos, mas também mantém as referências para e dos arquivos que estão sendo movidos. É possível ajustar o número de arquivos que podem ser movidos em lotes sem prejudicar as tarefas de criação e publicação.

>[!NOTE]
>
> A ferramenta Mover em massa funciona somente no nível da pasta. Se você quiser mover arquivos de tópico ou mapa individuais, use a ferramenta de movimentação regular da interface do Assets do Adobe Experience Manager.

Estes são alguns dos recursos fornecidos pela Ferramenta de movimentação em massa:

- Você pode ajustar o número de arquivos a serem processados em cada lote. Isso pode exigir que você execute alguns testes antes de chegar a um número ideal que seu sistema possa facilmente manipular.
- Os serviços de autoria e publicação são executados sem problemas sem qualquer interrupção da operação de movimentação.
- Ter controle total sobre o intervalo de tempo entre os processos em lote \(execução de\) subsequentes. Esse intervalo de tempo garante que a operação de pós-processamento seja concluída antes de iniciar o próximo lote de arquivos.

- Manuseio automático de pastas com o mesmo nome. Esse recurso garante que, mesmo que haja pastas com o mesmo nome sendo movidas, elas não sejam substituídas.

- Manuseio automático de referências para e dos arquivos sendo movidos.


Você deve considerar os seguintes pontos antes de executar o processo em lote:

- Se você planeja mover tópicos que estão atualmente em revisão, feche o processo de revisão em todos esses tópicos antes de movê-los. Não fechar a tarefa de revisão interromperá o processo de revisão.
- Você deve executar apenas uma única operação de movimentação em massa no sistema a qualquer momento. Isso garante o manuseio adequado de referências para e dos tópicos que estão sendo movidos.


Para mover arquivos em massa, execute as seguintes etapas:

1. Use o logotipo do Adobe Experience Manager na parte superior e escolha **Ferramentas**.
1. Select **Guides** da lista de ferramentas.
1. Select o bloco **Ferramenta de movimentação em massa**.
1. A página Ferramenta de movimentação em massa é exibida com base em sua configuração. Forneça os seguintes detalhes na página **Ferramenta de movimentação em massa**:

   <details>

   <summary> Cloud Services e sistema de arquivos baseado em UUID no local </summary>

   ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Selecionar <img src="images/info-icon.svg" width="25"> próximo a qualquer campo para ver mais detalhes sobre ele.


   - **Adicionar sufixo a pastas duplicadas**: caso esteja movendo pastas com o mesmo nome, você deve selecionar esta opção. Por exemplo, na captura de tela anterior, o **caminho do Source** contém o nome das pastas a serem movidas. A pasta chamada topic existe em dois locais diferentes — test-A e test-B. Ao selecionar essa opção, as pastas serão movidas com êxito. A primeira pasta movida será chamada de topic, enquanto a segunda pasta será chamada topic0. A operação de movimentação adiciona um sufixo em séries sequenciais \(0, 1, 2 e assim por diante\) às pastas com o mesmo nome.

     Se você estiver movendo pastas com o mesmo nome sem selecionar essa opção, a operação será anulada com uma mensagem.

   - **Caminho do Source\(s\)**: especifique o local das pastas que deseja mover.

     - **Procurar pasta** do Select  <img src="images/browse-folder-icon.svg" width="25"> para abrir a caixa de diálogo **Caminho do Select**. Select as pastas que você deseja mover e escolha **Select** para concluir o processo. Você pode selecionar várias pastas colocadas em locais diferentes no navegador de caminho. O caminho das pastas selecionadas será mantido, permitindo que você as revise ou modifique facilmente ao reabrir a caixa de diálogo.

     - Você também pode digitar ou copiar e colar o local de origem. Pressione Enter para adicionar a pasta à lista.

       As pastas selecionadas são listadas junto com seu caminho. Passe o mouse sobre a tag da pasta para visualizar o caminho completo.
     - Você também pode remover qualquer pasta selecionando **Remover** <img src="images/remove-folder.svg" width="25"> próximo à pasta.


   - **Caminho de destino**: especifique o local para onde deseja mover as pastas de origem.

     - **Procurar pasta** do Select <img src="images/browse-folder-icon.svg" width="25"> para abrir a caixa de diálogo procurar arquivo. Select o local para onde você deseja mover as pastas de origem. e escolha Select para concluir o processo.
     - Também é possível digitar ou copiar e colar o caminho de destino.

     A pasta selecionada é exibida junto com seu caminho na caixa de texto.


   - Select **Movimentação em massa**.

     O sistema inicia a movimentação dos arquivos do local de origem para o local de destino. Quando o processo for concluído, um resumo do processo de movimentação será mostrado à direita da página.

     ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

   </details>

   <details>

   <summary> Sistema de arquivos local não baseado em UUID </summary>

   ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Selecionar <img src="images/info-icon.svg" width="25"> próximo a qualquer campo para ver mais detalhes sobre ele.

   - **Tamanho do lote**: especifique o número de arquivos a serem movidos em um único lote. Os valores padrão são 50 arquivos.
   - **Intervalo de suspensão (segundos)**: especifique o tempo em segundos que o processo aguardará antes de iniciar o próximo lote. Durante esse intervalo de suspensão, o sistema corrige as referências de e para os arquivos movidos. O intervalo de suspensão padrão é de 60 segundos.


   - **Adicionar sufixo a pastas duplicadas**: caso esteja movendo pastas com o mesmo nome, você deve selecionar esta opção. Por exemplo, na captura de tela anterior, o **Caminho do Source** contém o nome das pastas a serem movidas. A pasta chamada topic existe em dois locais diferentes — test-A e test-B. Ao selecionar essa opção, as pastas serão movidas com êxito. A primeira pasta movida será chamada de topic, enquanto a segunda pasta será chamada topic0. A operação de movimentação adiciona um sufixo em séries sequenciais \(0, 1, 2 e assim por diante\) às pastas com o mesmo nome.

     Se você estiver movendo pastas com o mesmo nome sem selecionar essa opção, a operação será anulada com uma mensagem.

   - **Atualizar referências de arquivos com check-out**: se você estiver movendo pastas contendo arquivos com check-out, é recomendável selecionar esta opção. Se você selecionar essa opção, todos os arquivos com check-out serão salvos e terão check-in feito com uma nova revisão. Essa nova revisão é então movida para o local de destino.

     Se você não selecionar essa opção, os arquivos com check-out serão movidos para a pasta de destino com o mesmo status de check-out. No entanto, pode haver alguma perda de dados nesse processo de movimentação.


   - **Caminho do Source\(s\)**: especifique o local das pastas que deseja mover.

     - **Procurar pasta** do Select  <img src="images/browse-folder-icon.svg" width="25"> para abrir a caixa de diálogo **Caminho do Select**. Select as pastas que você deseja mover e escolha **Select** para concluir o processo. Você pode selecionar várias pastas colocadas em locais diferentes no navegador de caminho. O caminho das pastas selecionadas será mantido, permitindo que você as revise ou modifique facilmente ao reabrir a caixa de diálogo.

     - Você também pode digitar ou copiar e colar o local de origem. Pressione Enter para adicionar a pasta à lista.

       As pastas selecionadas são listadas junto com seu caminho. Passe o mouse sobre a tag da pasta para visualizar o caminho completo.
     - Você também pode remover qualquer pasta selecionando **Remover** <img src="images/remove-folder.svg" width="25"> próximo à pasta.


   - **Caminho de destino**: especifique o local para onde deseja mover as pastas de origem.

     - **Procurar pasta** do Select <img src="images/browse-folder-icon.svg" width="25"> para abrir a caixa de diálogo procurar arquivo. Select o local para onde você deseja mover as pastas de origem. e escolha Select para concluir o processo.
     - Também é possível digitar ou copiar e colar o caminho de destino.

       A pasta selecionada é exibida junto com seu caminho na caixa de texto.

   - Select **Movimentação em massa**.

     O sistema inicia a movimentação dos arquivos do local de origem para o local de destino. Quando o processo for concluído, um resumo do processo de movimentação será mostrado à direita da página.
     ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
</details>

## Pesquisar conteúdo DITA

Por padrão, o Adobe Experience Manager não reconhece o conteúdo DITA e, portanto, não fornece nenhum mecanismo para pesquisar conteúdo DITA em seu repositório. O Experience Manager Guides adiciona uma camada sobre o Adobe Experience Manager, que permite que o Adobe Experience Manager entenda e processe conteúdo DITA. O recurso Pesquisar conteúdo DITA no Experience Manager Guides permite pesquisar conteúdo DITA no repositório do Adobe Experience Manager.

>[!NOTE]
>
>O administrador do sistema pode configurar o componente de pesquisa **Elemento DITA** e, em seguida, usar o recurso da interface do usuário do Adobe Experience Manager Assets. Para obter mais detalhes, *Adicione o componente de pesquisa Elemento DITA na seção da interface do usuário do Assets* em Instalar e configurar o Adobe Experience Manager Guides as a Cloud Service.

Usando o recurso de pesquisa, você pode:

- Pesquisar conteúdo DITA com base em um valor de elemento; por exemplo, `author`= xml
- Procurar conteúdo DITA com base em um valor de atributo; por exemplo, `@platform`= janelas
- Use uma combinação de elemento DITA e valor de atributo; por exemplo, `author`= xml `AND` `@platform`= janelas

Execute as seguintes etapas para pesquisar conteúdo DITA no repositório do Adobe Experience Manager:

1. Abra a interface do Assets.

1. No painel à esquerda, selecione **Filtros**.

   ![](images/left-rail-filter.png){width="450" align="center"}

   As opções de filtragem de conteúdo são mostradas no painel esquerdo. Você também encontrará a opção de filtragem Elemento DITA, que é usada para filtrar conteúdo DITA.

   ![](images/dita-element-search.png){width="450" align="center"}

1. *\(Opcional\)* No campo **Diretório de Pesquisa do Select**, procure o local em que deseja pesquisar.

1. No filtro **Elemento DITA**, forneça o **Nome do Elemento**, o **Atributo** e um valor que você deseja pesquisar. Por exemplo, para pesquisar documentos que tenham o elemento `author` que seja o criador `@type`, você precisa fornecer as informações conforme mostrado na seguinte captura de tela:

   ![](images/search-params.png){width="650" align="center"}

   Os critérios de pesquisa inseridos no filtro **Elemento DITA** são mostrados na parte superior da barra de pesquisa. Os arquivos correspondentes aos critérios de pesquisa são mostrados na área **Resultados da Pesquisa**.

   Considere os pontos a seguir ao especificar os critérios de pesquisa:

   - Para procurar uma frase exata, digite a frase no campo Valor entre aspas `"`pesquisa de frase`"`.
   - Você pode adicionar até 3 critérios de pesquisa de elemento DITA.
   - Caso especifique vários critérios de pesquisa, todos eles serão combinados usando a lógica E.
   - Não é possível usar caracteres curingas nos critérios de pesquisa. Por exemplo, para procurar uma plataforma \(atributo\) com o valor Windows—você não pode especificar \*formulário ou Janela?s.

**Filtro de status de check-out na pesquisa**

Além do filtro Elemento DITA, o Experience Manager Guides também permite pesquisar conteúdo com base no status da finalização. Isso é útil quando você deseja filtrar rapidamente os arquivos cujo check-out foi feito por você e deseja fazer o check-in deles novamente.

Execute as seguintes etapas para procurar arquivos com base no status de check-out:

1. Abra a interface do Assets.

1. **Filtro** do Select no painel esquerdo.
1. Insira sua palavra-chave de pesquisa na barra de Pesquisa.
1. Aplique os filtros necessários no painel esquerdo.

   Por exemplo, você pode aplicar o filtro **Status de check-out** para mostrar os tópicos com check-out ou check-in. Você pode refinar ainda mais essa lista escolhendo o usuário ou grupo na lista Retirado por.

   O resultado da pesquisa é exibido.


## Excluir arquivos

A exclusão de arquivos do repositório do Adobe Experience Manager é um recurso restrito, controlado pelo administrador do sistema. Com base nas configurações, a exclusão de arquivos pode ser restrita se forem:

- Retirado
- Têm referências de entrada ou saída

Também é possível excluir arquivos somente se você pertencer a um grupo de usuários específico que tenha privilégios para excluir arquivos.

>[!NOTE]
>
> Para obter mais detalhes sobre as configurações no gerenciamento de arquivos, exiba *Impedir exclusão de arquivos com check-out* e *Impedir exclusão de arquivos referenciados* nas seções Instalar e configurar o Adobe Experience Manager Guides as a Cloud Service.

Se o administrador tiver dado permissão de exclusão de arquivo a todos os usuários, a seguinte mensagem será exibida quando você excluir arquivos que contenham referências:

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

Nesse cenário, é possível excluir arquivos de forma forçada sem remover as referências de entrada ou saída dos arquivos.

Se as permissões de exclusão forem fornecidas a um grupo de usuários específico, a mensagem acima também será exibida para os usuários pertencentes a esse grupo. No entanto, para outros usuários, a seguinte mensagem é exibida:

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

Nesse cenário, os usuários não poderão excluir arquivos até que todas as referências recebidas e enviadas sejam removidas.

## Trabalhar com mídia e outros arquivos não DITA

Arquivos não-DITA, como imagens, arquivos multimídia, arquivos ZIP, PDFs e arquivos DOCX, são parte integrante do seu conteúdo. Ao fazer upload e gerenciar o conteúdo, talvez também seja necessário consultar as versões anteriores desses arquivos.

O Adobe Experience Manager Guides permite visualizar arquivos que não são DITA, visualizar seu histórico de versões e gerenciar rótulos de versão. Você pode usar rótulos de versão para identificar versões específicas de arquivos para versões de conteúdo e gerenciamento de linha de base.

Você pode gerenciar as versões de arquivos que não são DITA por meio da interface do usuário do Assets ou diretamente do Editor.

### Uso do Editor

Você pode abrir arquivos que não são DITA diretamente no Editor para visualizar seu conteúdo e gerenciar suas versões sem navegar até a interface do usuário do Assets.

>[!NOTE]
>
> Arquivos não DITA, como imagens, arquivos multimídia, arquivos ZIP, PDFs e arquivos DOCX, são abertos em um modo não editável no Editor. Você pode visualizar as versões e gerenciar os rótulos de versão, mas não pode modificar o conteúdo diretamente do Editor.


Execute as seguintes etapas para exibir e gerenciar o histórico de versões e os rótulos de um arquivo não DITA:

1. Abra o **Editor** e navegue até o arquivo não-DITA necessário no Explorer.
2. Clique duas vezes no arquivo para abri-lo no Editor.

   O arquivo é aberto em uma nova guia e exibe sua visualização.

   >[!NOTE]
   >
   > Para arquivos que não podem ser renderizados, uma miniatura ou representação disponível é exibida no Editor. Se uma visualização não estiver disponível, uma mensagem apropriada de espaço reservado será exibida.

   As informações da versão atual do arquivo selecionado são exibidas na [Barra de Ferramentas](./web-editor-toolbar.md).

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. Selecione o menu suspenso **Menu** na barra de ferramentas e escolha uma das seguintes opções:

   - **Histórico de versões**: abre a caixa de diálogo Histórico de Versões, na qual você pode exibir as versões disponíveis do arquivo, juntamente com seus rótulos e comentários associados. É possível comparar versões e reverter para uma versão anterior.

   - **Rótulo de versão**: abre a caixa de diálogo Rótulo de Versão, na qual você pode selecionar uma versão na lista suspensa e exibir seus rótulos associados. É possível adicionar ou atualizar rótulos de versão usando as opções disponíveis. A caixa de diálogo também exibe uma pré-visualização da versão de arquivo selecionada, se disponível.

   Para obter mais informações, exiba as seções Histórico da versão e Rótulos da versão na [Barra de ferramentas do Editor](./web-editor-toolbar.md#menu-dropdown).

4. Faça as alterações necessárias nos rótulos da versão ou revise as informações da versão.

### Uso da interface do Assets

Execute as seguintes etapas para exibir o histórico de versões de um arquivo não-DITA:

1. Acesse o arquivo na **interface do Assets**.
1. Select o arquivo para o qual você deseja exibir o histórico de versões.
1. No painel à esquerda, selecione **Histórico de Versões** e selecione uma versão.
1. Você também pode visualizar as miniaturas das diferentes versões em Histórico de versões.

   Por exemplo, a opção de gerenciamento de versão disponível para um arquivo de imagem é exibida da seguinte maneira:

   ![](images/media-version-history-icon.png){align="center"}

   Da mesma forma, a opção de gerenciamento de versão para um arquivo do PDF é exibida da seguinte maneira:

   ![](images/pdf-version-management.png){align="center"}

1. Nas versões listadas, selecione aquela que você deseja usar como a versão base e selecione **Visualizar Versão**. A visualização da versão selecionada é mostrada na janela Visualização de versão.

   ![](images/media-version-preview.png){width="650" align="center"}

Você também pode gerenciar os rótulos de versão do arquivo no painel Histórico de versão.





**Tópico pai:**&#x200B;[&#x200B; Gerenciar conteúdo](authoring.md)
