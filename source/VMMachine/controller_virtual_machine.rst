Máquina virtual - VirtualBox
===============================================

Visão geral
------------------------------------------------------------

Este manual descreve a instalação e o uso da máquina virtual FAIRINO SimMachine.

Instruções de operação
------------------------------------------------------------

Instalação do software de máquina virtual
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Este manual utiliza o VirtualBox como exemplo para ilustração.

Pesquise o site oficial do VirtualBox no navegador ou acesse diretamente https://www.virtualbox.org/wiki/Downloads para baixar o pacote de instalação. Após o download, instale com a configuração padrão.

Versão utilizada na demonstração deste manual: Version 7.1.12.

.. image:: controller_virtual_machine/001.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-1 Interface do VirtualBox

Ativação da máquina virtual
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Importação da imagem
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

1. Baixe a imagem da máquina virtual FAIRINO_SimMachine.zip e extraia-a, por exemplo, para o caminho: D:\FAIRINO_SimMachine.
2. Abra o software VirtualBox, clique no botão "Registrar" e, na janela pop-up, para o computador virtual, selecione o arquivo no formato .vbox na pasta FAIRINO_SimMachine sob o caminho de extração e clique em "Abrir". Caminho conforme mostrado na Figura 2-2.

.. image:: controller_virtual_machine/002.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-2 Seleção da máquina virtual

.. note:: Nota: se o arquivo no formato .vbox não for encontrado na pasta extraída, consulte a seção "Criação manual da máquina virtual" para importar a imagem.

3. Selecione a máquina virtual FAIRINO_SimMachine, clique no botão "Iniciar" para abrir a máquina virtual, conforme mostrado na Figura 2-3.

.. image:: controller_virtual_machine/003.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-3 Interface da máquina virtual

Acesso ao WebApp
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

**Método 1**: Acesso ao WebApp no Windows

1. Clique duas vezes no aplicativo get_ip na área de trabalho; o endereço IP da máquina virtual será exibido automaticamente na janela.

.. image:: controller_virtual_machine/004.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-4 Interface do get_ip

.. note:: Nota: se a obtenção falhar, clique com o botão direito na área de trabalho para abrir "Open Terminal Here", digite ifconfig e pressione Enter. Conforme mostrado na figura, o IP da máquina virtual é "192.168.56.101".

.. image:: controller_virtual_machine/005.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-5 Interface de obtenção de IP no terminal

2. Após obter o IP, acesse diretamente esse IP no navegador do Windows, como "192.168.56.101", para entrar no WebApp.

.. image:: controller_virtual_machine/006.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-6 Acesso ao WebApp pelo IP da máquina virtual

**Método 2**: Acesso direto na máquina virtual

Clique duas vezes no aplicativo Web Browser na área de trabalho; o navegador acessará automaticamente e irá para o WebApp. Se a configuração de hardware do computador ou da máquina virtual for baixa e ocorrerem travamentos na tela, recomenda-se usar o Método 1.

.. image:: controller_virtual_machine/007.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-7 Acesso direto ao WebApp na máquina virtual

Criação manual da máquina virtual (solução alternativa)
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

1. Se a imagem já foi ativada com sucesso e o WebApp foi acessado por meio da seção 2.2.1, esta seção pode ser ignorada.

2. Abra o VirtualBox, clique no botão "Novo" e a janela de criação de nova máquina virtual será exibida.

Insira FAIRINO_SimMachine como nome da máquina virtual; selecione o caminho de extração da imagem D:\FAIRINO_SimMachine como pasta; selecione "Não especificado" para o disco óptico virtual; selecione Linux como tipo, Oracle Linux como Subtype e Oracle Linux (64-bit) como versão.

.. image:: controller_virtual_machine/008.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-8 Configuração da nova máquina virtual

3. Entre na página "Disco rígido virtual", selecione "Usar um arquivo de disco rígido virtual existente" e clique no botão "Procurar".

.. image:: controller_virtual_machine/009.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-9 Configuração da nova máquina virtual

4. Na janela de seleção do disco rígido virtual, clique no botão "Registrar", selecione o arquivo com sufixo .vmdk no caminho de extração e, após a confirmação, clique em "Escolher".

.. image:: controller_virtual_machine/010.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-10 Configuração da nova máquina virtual

5. Clique em "Concluir"; a máquina virtual foi criada e você retornará à interface principal do software.
6. Selecione a máquina virtual recém-criada e, na barra de configurações à direita, defina o controlador de vídeo como "VBoxVGA" e a rede como "Rede Host-Only".

.. image:: controller_virtual_machine/011.png
   :width: 6in
   :align: center

.. centered:: Figura 1.2-11 Configuração do controlador de vídeo e da rede

7. Clique em "Iniciar" para executar a imagem FAIRINO SimMachine.
8. Após a conclusão da inicialização, consulte a seção 2.2.2 "Acesso ao WebApp" para uso.