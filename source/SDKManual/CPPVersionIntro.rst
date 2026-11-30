Notas de Atualização de Versão
==========================================

.. toctree:: 
    :maxdepth: 5

.. list-table::
   :widths: 10 10 30
   :header-rows: 0
   :align: center

   * - **Número da Versão**
     - **Data**
     - **Descrição da Atualização**

   * - V4.0.2
     - 2026-11-27
     - | 1. Modificada a interface WeaveSetPara() de configuração de parâmetros de oscilação, adicionando os parâmetros weavePendulumLength (comprimento da oscilação pendular) e weavePendulumAngle (ângulo da oscilação pendular), com valor padrão 0; quando a oscilação pendular não está ativada, ainda é enviada com os 14 parâmetros originais, compatível com controladores mais antigos;
       | 2. Modificadas as interfaces SetAxleLuaEnableDeviceType(), GetAxleLuaEnableDeviceType(), GetAxleLuaEnableDevice(), adicionando o item de ativação do dispositivo ventosa terminal;
       | 3. Modificada a interface DataPackageUpgrade() de upload do pacote de backup de dados, adicionando parâmetros para indicar se deve carregar os parâmetros de configuração de segurança e a senha de segurança, com os parâmetros de configuração de segurança não carregados por padrão;
       | 4. Adicionada a interface GetDHCompenMode() para obter o modelo de compensação DH do robô;
       | 5. Adicionada a interface GetDHAllParam() para obter os parâmetros DH2.0 do robô, com saída de cinco grupos de parâmetros: d, a, alpha, beta e theta;
       | 6. Adicionada a interface SetCartOffsetRT() de configuração de offset de movimento em tempo real, enviada com baixa latência através do frame de comando 8080 (cmdID 1368);
       | 7. Adicionadas as interfaces de configuração de parâmetros de soldagem SetWeldType(), SetWeldCompany(), SetWeldWFS(), SetWeldArcLen(), SetWeldArcCtrl(), SetWeldSlot(), SetWeldDisable(), e as interfaces de configuração de palavras de controle personalizadas UDP SetweldWFSUdpNum(), SetWeldArcLenUdpNum(), SetWeldArcCtrlUdpNum(), SetWeldSlotUdpNum(), SetWeldDisableExtDoNum(), SetWeldSynStateExtDINum();
       | 8. Adicionadas as interfaces de retroalimentação de estado de soldagem GetWeldSynState() para obter o estado sinérgico, GetWeldWfsFeedback() para obter a velocidade real de alimentação do arame, e a interface de configuração da palavra de estado SetWeldWfsFeedbackUdpNum();
       | 9. Adicionadas as interfaces da ventosa terminal SetAxleSuckerFunc(), GetAxleSuckerFunc(), SetAxleSuckerCtrl(), SetAxleSuckerAct(), GetAxleSuckerState(), WaitAxleSuckerState(); os códigos de função da ventosa terminal adicionam Bit11-ativação do controle do canal um e Bit12-ativação do controle do canal dois;

   * - V4.0.1
     - 2026-10-27
     - | 1. Modificadas as descrições dos parâmetros do comando GetGripperMotionDone() para obter o estado de movimento da garra e do comando GripperWaitMotionDone() para aguardar a conclusão do movimento da garra; o parâmetro de estado de movimento da garra adiciona o estado de movimento concluído e queda do objeto detectada;
       | 2. Modificado o comando ServoMoveStart() de início do movimento servo, adicionando as configurações dos parâmetros tempo de filtragem e ganho;
       | 3. Adicionados os comandos DataPackageUpgrade() e GetDataPackageUpgradeProgress() para atualização por upload do pacote de backup de dados do robô e para obter a porcentagem de progresso da atualização, incluindo exemplos de código;
       | 4. Adicionado o comando GetJointAllParamUpgradeProgress() para obter a porcentagem de progresso da atualização de todos os parâmetros das juntas do robô, incluindo um exemplo de código;

   * - V4.0.0
     - 2026-09-23
     - | 1. Modificada a interface FRRobot() de instanciação do robô, adicionando a configuração do parâmetro de ativação da criptografia TLS para a comunicação do protocolo de comando integrado no SDK;
       | 2. Modificada a descrição dos parâmetros da interface SetWeldMachineCtrlMode() para definir o modo de controle da máquina de solda, adicionando os modos com pulso e sem pulso para máquinas de solda Panasonic;
       | 3. Adicionado o comando SendTCPFrame() para enviar quadros de comando personalizados via TCP 8080, incluindo um exemplo de código;
       | 4. Adicionado o comando TCFToAllJoint() para obter 8 conjuntos de soluções inversas do robô, incluindo um exemplo de código;
       | 5. Adicionado o comando SetPhySpeedInstant() para definir a velocidade física em tempo real, incluindo um exemplo de código;
       | 6. Adicionado o comando MtlsLink() para definir o caminho do certificado de criptografia de comunicação TLS para o protocolo de comando integrado no SDK, incluindo um exemplo de código;
       | 7. Adicionadas descrições de alguns códigos de erro do SDK.

   * - V3.9.9
     - 2026-09-01
     - | 1. Modificada a descrição dos parâmetros da interface GetGripperMotionDone() para obtenção do estado da garra, atualizada a definição do estado da garra;
       | 2. Modificada a GetInverseKinExaxis(), a interface de solução de cinemática inversa que inclui posições de eixos estendidos, adicionados parâmetros de configuração de juntas com valor padrão -1 referenciando a configuração atual de juntas;
       | 3. Modificadas as interfaces de controle de força FT_SpiralSearch(), FT_LinInsertion() e FT_FindSurface() para adicionar parâmetros de estratégia de tratamento para quando nenhuma força/torque for detectado;
       | 4. Modificadas as descrições dos parâmetros da interface de configuração da função CIO da caixa de controle do robô SetDIConfig(), GetDIConfig(), SetDOConfig(), GetDOConfig(), atualizados os nomes de funções e códigos de função recém-adicionados;
       | 5. Modificados os exemplos de código de controle básico do robô, adicionados exemplos de código para alternância para o modo manual de alta velocidade;
       | 6. Adicionado o comando ServoJ() para movimento em modo servo no espaço de juntas (entrada multiponto) e exemplos de código;
       | 7. Adicionado o comando GetSafetyParamsCheckSum() para obtenção do checksum dos parâmetros de configuração de segurança, o comando SafetyOPPasswordCheck() para verificação de senha de operação de segurança e exemplos de código;
       | 8. Adicionado o comando GripperWaitMotionDone() para aguardar a conclusão do movimento da garra e exemplos de código;
       | 9. Adicionado o comando SetRobotTime() para sincronizar o horário do sistema com o robô e exemplos de código;
       | 10. Adicionadas as configurações SetSafetyDIConfig() para função CI de dois canais de segurança, SetSafetyDOConfig() para função CO de dois canais de segurança e exemplos de código;
       | 11. Adicionado o comando HiSpeedManualSwitch() para alternar para o modo manual de alta velocidade;
       | 12. Adicionados exemplos de código para sobreposição de oscilação durante a reprodução da trajetória do sensor laser;

   * - V3.9.8
     - 2026-07-27
     - | 1. Atualizada a estrutura de feedback de status do robô para incluir o status de execução do programa LUA atual do robô: 0 - programa não em execução; 1 - programa em execução (incluindo programa pausado);
       | 2. Atualizadas as descrições dos parâmetros para as interfaces SetExToolCoord() e SetExToolList() para configuração do sistema de coordenadas da ferramenta externa e da lista de sistemas de coordenadas de ferramentas. Os números dos sistemas de coordenadas de ferramentas externas foram atualizados para 20-39. Atualizados os exemplos de código para operações com sistemas de coordenadas de ferramentas externas.
       | 3. Adicionada a capacidade de recuperar parâmetros de tipo de ferramenta, posição de instalação, ID da ferramenta e número de carga à interface GetToolCoordWithID() para obtenção de parâmetros do sistema de coordenadas da ferramenta.
       | 4. Adicionada a capacidade de recuperar parâmetros do sistema de coordenadas de referência à interface GetWObjCoordWithID() para obtenção de parâmetros do sistema de coordenadas da peça.
       | 5. Adicionada a capacidade de recuperar parâmetros de pose do sistema de coordenadas da peça montado na extremidade do robô à interface GetExToolCoordWithID() para obtenção de parâmetros do sistema de coordenadas da ferramenta externa.
       | 6. Adicionada a capacidade de recuperar o número do eixo estendido e os parâmetros de flag de calibração à interface GetExAxisCoordWithID() para obtenção de parâmetros do sistema de coordenadas do eixo estendido.
       | 7. Adicionadas configurações de parâmetros de velocidade de segurança das juntas do robô à interface SetVelReducePara() para configuração da velocidade de segurança do robô.
       | 8. Adicionado um exemplo de aquisição do modo de controle da máquina de solda ao exemplo de código de configuração de parâmetros de soldagem.
       | 9. Adicionados exemplos de código para obtenção de configurações de funções DI estendidas e DO estendidas ao exemplo de código de configuração de sinais de soldagem IO estendidos.
       | 10. Adicionado um novo exemplo de código para configuração da velocidade de segurança das juntas do robô;
       | 11. Adicionada uma nova interface WaitStationaryMotionDone() para aguardar a conclusão do movimento vazio em posição;
       | 12. Adicionada uma nova interface SetStationaryTrackPara() para configuração de parâmetros de rastreamento em posição da esteira transportadora, juntamente com um exemplo de código de rastreamento em posição da esteira transportadora;
       | 13. Adicionadas novas interfaces WorkPieceTrsfStart() e WorkPieceTrsfEnd() para início e fim da transformação do sistema de coordenadas da peça, juntamente com um exemplo de código de transformação do sistema de coordenadas da peça.
       | 14. Adicionada a interface GetWeldMachineCtrlMode() para obtenção do modo de controle da máquina de solda.
       | 15. Adicionadas as interfaces GetExtDIConfig() e GetExtDOConfig() para obtenção das configurações das funções DI estendidas e DO estendidas.

   * - V3.9.7
     - 2026-06-25
     - | 1. Estrutura de feedback de status do robô atualizada: adicionado status de detecção de objeto ao sinal de conclusão de movimento da garra; adicionado às falhas da garra: 2-erro de comando, 3-queda de peça, outros-código de falha da garra +3;
       | 2. Exemplos de código para reset de saída após parada/pausa do programa LUA atualizados; interface de carregamento de arquivo lua otimizada para exigir apenas o nome do arquivo lua, não mais o caminho.
       | 3. Exemplos de código para calibração TCP do sensor fotoelétrico atualizados; interface de carregamento de arquivo otimizada para exigir apenas o nome do arquivo lua, não mais o caminho.
       | 4. Exemplos de código para configuração de velocidade durante execução de trajetória atualizados; interface de carregamento de arquivo de trajetória J otimizada para exigir apenas o nome do arquivo de trajetória J, não mais o caminho.
       | 5. Exemplos de código para reprodução de arquivo de trajetória J do robô atualizados; interface de carregamento de arquivo de trajetória J otimizada para exigir apenas o nome do arquivo de trajetória J, não mais o caminho.
       | 6. Exemplos de código para reprodução de trajetória (antecipação de trajetória) atualizados; interface de carregamento de arquivo de trajetória J otimizada para exigir apenas o nome do arquivo de trajetória J, não mais o caminho.
       | 7. O parâmetro nome do programa job na interface LoadDefaultProgConfig() agora requer apenas o nome do arquivo lua, não mais o caminho.
       | 8. O parâmetro nome do programa job na interface ProgramLoad() agora requer apenas o nome do arquivo lua, não mais o caminho.
       | 9. O parâmetro nome do programa job na interface GetLoadedProgram() agora requer apenas o nome do arquivo lua, não mais o caminho.
       | 10. Exemplos de código para operações de programa LUA do robô atualizados; interface de carregamento de arquivo otimizada para exigir apenas o nome do arquivo lua, não mais o caminho.
       | 11. Adicionado parâmetro de status de habilitação da mão destra à interface SetAxleLuaEnableDeviceType();
       | 12. Adicionado parâmetro de status de habilitação da mão destra à interface GetAxleLuaEnableDeviceType();
       | 13. Adicionado parâmetro de status de número do dispositivo habilitado para mão destra à interface GetAxleLuaEnableDevice();
       | 14. Array de códigos de função da garra expandido para 32 em SetAxleLuaGripperFunc(), adicionado controle de garra rotativa, etc.;
       | 15. Array de códigos de função da garra expandido para 32 em GetAxleLuaGripperFunc(), adicionado status de garra rotativa, etc.;
       | 16. Corrigido erro de nome de interface em SetCoderCompenParams();
       | 17. Adicionada interface SetDexterousHandsMove() para controlar o movimento da mão destra.
       | 18. Adicionada interface SetDexterousHandsAct() para controlar o reset e ativação da mão destra.
       | 19. Adicionada interface ClearDexterousHandsError() para limpar erros da mão destra.
       | 20. Adicionada interface SetDexterousHandsFunc() para definir as funções de controle de ação da mão destra habilitadas.
       | 21. Adicionada interface GetDexterousHandsFunc() para obter as funções de controle de ação da mão destra habilitadas.
       | 22. Adicionadas SetWeaveBackCenterConfig(), GetWeaveBackCenterConfig() para definir e obter os parâmetros de retorno ao ponto zero do ciclo ao final da oscilação.
       | 23. Adicionada interface SetWeaveOffsetRT() para definir deslocamento em tempo real da oscilação;
       | 24. Adicionada interface SetSpeedInstant() para definição de velocidade em tempo real;

   * - V3.9.6
     - 2026-05-26
     - | 1.Estrutura de feedback de estado do robô atualizada, adicionado status do número do sistema de coordenadas dos eixos de extensão;
       | 2.Tipo de enumeração de configuração de feedback de estado do robô atualizado, adicionada enumeração de configuração do número do sistema de coordenadas dos eixos de extensão;
       | 3.Adicionada interface ExtAxisGetParamConfig() para obter a configuração de parâmetros dos eixos de extensão UDP;
       | 4.Adicionada interface ServoJV() para movimento em modo servo de velocidade no espaço das juntas do robô;
       | 5.Adicionada interface ServoMITStart() para início do controle MIT das juntas do robô;
       | 6.Adicionada interface ServoMITEnd() para fim do controle MIT das juntas do robô;
       | 7.Adicionada interface ServoMIT() para controle MIT das juntas do robô;
       | 8.Adicionada interface SetLaserWeldingParam() para configuração de parâmetros de soldagem a laser do robô;
       | 9.Adicionada interface SetLaserWeldingStartEnd() para definir início/parada da soldagem a laser do robô;
       | 10.Adicionada interface SetLaserWeldingEnable() para habilitar/desabilitar a máquina de solda a laser;
       | 11.Adicionada interface ResetLaserWeldingErr() para redefinir falhas da máquina de solda a laser;
       | 12.Adicionada interface GetLaserWeldingRunningState() para obter o estado de funcionamento da máquina de solda a laser;
       | 13.Adicionada interface GetLaserWeldingErrState() para obter o estado de falha da máquina de solda a laser;
       | 14.Adicionada interface GetLaserWeldingParamTarget() para obter os parâmetros de configuração da soldagem a laser;
       | 15.Adicionada interface GetLaserWeldingParamActual() para obter os parâmetros de configuração atualmente ativos da máquina de solda a laser;
       | 16.Adicionada interface SetLaserWeldingEnableExtDoNum() para configurar a porta DO de habilitação de IO estendido da máquina de solda a laser;
       | 17.Adicionada interface SetLaserWeldingStartExtDoNum() para configurar a porta DO de início de IO estendido da máquina de solda a laser;
       | 18.Adicionada interface SetLaserWeldingErrResetExtDoNum() para configurar a porta DO de redefinição de falha de IO estendido da máquina de solda a laser;
       | 19.Adicionada interface SetLaserWeldingRunningStateExtDiNum() para configurar a porta DI de estado de funcionamento (estado laser ligado) de IO estendido da máquina de solda a laser;
       | 20.Adicionada interface SetLaserWeldingErrStateExtDiNum() para configurar a porta DI de estado de falha de IO estendido da máquina de solda a laser.

   * - V3.9.5
     - 2026-04-24
     - | 1.Interface SetTrajectoryJSpeed() adiciona os modos de redução de velocidade e comutação direta;
       | 2.Interface FieldBusSlaveWriteAO() altera o tipo de valor de escrita para double, onde AO0~AO15 são do tipo inteiro e AO16~AO31 são do tipo ponto flutuante;
       | 3.Interface FieldBusSlaveReadAI() altera o tipo de valor de leitura para double, onde AI0~AI15 são do tipo inteiro e AI16~AI31 são do tipo ponto flutuante;
       | 4.Tipo de estrutura de feedback de estado do robô atualizado;
       | 5.Adicionado tipo de enumeração de configuração de feedback de estado do robô;
       | 6.Adicionada interface SetRobotRealtimeStateConfig() para configurar o feedback de estado CNDE do robô;
       | 7.Adicionada interface AddRobotRealtimeState() para adicionar um estado do robô à configuração de estado CNDE;
       | 8.Adicionada interface DeleteRobotRealtimeState() para remover um estado do robô da configuração de estado CNDE;
       | 9.Adicionada interface SetRobotRealtimeStatePeriod() para definir o período de feedback de estado CNDE;
       | 10.Adicionada interface GetRobotRealtimeStateConfig() para obter todos os conjuntos de estados e o período do feedback de estado CNDE atual.

   * - V3.9.4
     - 2026-03-25
     - | 1. A interface ServoJTStart() adicionou um parâmetro de seleção de tipo de comunicação, suportando comunicação XMLPRC/UDP;
       | 2. A interface ServoJTEnd() adicionou um parâmetro de seleção de tipo de comunicação, suportando comunicação XMLPRC/UDP;
       | 3. A interface ServoJT() adicionou um parâmetro de seleção de tipo de comunicação, suportando comunicação XMLPRC/UDP;
       | 4. A interface ServoMoveStart() adicionou um parâmetro de seleção de tipo de comunicação, suportando comunicação XMLPRC/UDP;
       | 5. A interface ServoMoveEnd() adicionou um parâmetro de seleção de tipo de comunicação, suportando comunicação XMLPRC/UDP;
       | 6. A interface ServoJ() adicionou um parâmetro de seleção de tipo de comunicação, suportando comunicação XMLPRC/UDP;
       | 7. A interface SetWeldMachineCtrlMode() adicionou um parâmetro de seleção de modo de controle;
       | 8. A interface ExtDevGetUDPComParam() adicionou a obtenção de um parâmetro de comunicação UDP: se reconectar automaticamente após reiniciar o painel de controle;
       | 9. Adicionada a interface SetAxleGenComEnable() para ativar a função de passagem direta na extremidade;
       | 10. Adicionada a interface SndRcvAxleGenComCmdData() para enviar dados aperiódicos na extremidade e aguardar resposta;
       | 11. Adicionada a interface SetRobotStopOnComDisc() para parar a operação do robô quando a comunicação da porta é desconectada;
       | 12. Adicionada a interface GetRobotStopOnComDisc() para obter o parâmetro de parada do robô quando a comunicação da porta é desconectada;
       | 13. Adicionada a interface SetDIConfig() para definir a função da porta CI configurável do painel de controle;
       | 14. Adicionada a interface GetDIConfig() para obter a função da porta CI configurável do painel de controle;
       | 15. Adicionada a interface SetDOConfig() para definir a função da porta CO configurável do painel de controle;
       | 16. Adicionada a interface GetDOConfig() para obter a função da porta CO configurável do painel de controle;
       | 17. Adicionada a interface SetToolDIConfig() para definir a função da porta End-CI configurável da extremidade;
       | 18. Adicionada a interface GetToolDIConfig() para obter a função da porta End-CI configurável da extremidade;
       | 19. Adicionada a interface SetDIConfigLevel() para definir o estado ativo da porta CI configurável do painel de controle;
       | 20. Adicionada a interface GetDIConfigLevel() para obter o estado ativo da porta CI configurável do painel de controle;
       | 21. Adicionada a interface SetDOConfigLevel() para definir o estado ativo da porta CO configurável do painel de controle;
       | 22. Adicionada a interface GetDOConfigLevel() para obter o estado ativo da porta CO configurável do painel de controle;
       | 23. Adicionada a interface SetToolDIConfigLevel() para definir o estado ativo da porta CI configurável da extremidade;
       | 24. Adicionada a interface GetToolDIConfigLevel() para obter o estado ativo da porta CI configurável da extremidade;
       | 25. Adicionada a interface SetStandardDILevel() para definir o estado ativo do DI padrão do painel de controle;
       | 26. Adicionada a interface GetStandardDILevel() para obter o estado ativo do DI padrão do painel de controle;
       | 27. Adicionada a interface SetStandardDOLevel() para definir o estado ativo do DO padrão do painel de controle;
       | 28. Adicionada a interface GetStandardDOLevel() para obter o estado ativo do DO padrão do painel de controle;
       | 29. Adicionada a interface SetExAxisCmdDoneTimeUDP() para definir o tempo de conclusão do posicionamento do eixo de extensão;
       | 30. Adicionada a interface OpenLuaDownload() para baixar o arquivo Lua de protocolo aberto;
       | 31. Adicionada a interface OpenLuaDelete() para excluir o arquivo Lua de protocolo aberto;
       | 32. Adicionada a interface AllOpenLuaDelete() para excluir o arquivo Lua de protocolo aberto;
       | 33. Adicionada a interface SendUDPFrameUDP() para enviar quadro de comando;
       | 34. Adicionada a interface SetCmdRpyCallback() para definir a função de retorno de chamada do resultado da execução do comando enviado pelo SDK via UDP;
       | 35. Adicionada a interface SetVelReducePara() para definir os parâmetros de velocidade segura;
       | 36. Adicionada a interface OriginPointWeaveStart() para iniciar oscilação em ponto fixo;
       | 37. Adicionada a interface OriginPointWeaveEnd() para encerrar oscilação em ponto fixo;
       | 38. Adicionada a interface SetUserLEDColor() para definir a cor do LED da extremidade do robô personalizada pelo usuário;
       | 39. Adicionada a interface MoveToTPDStart() para mover para o início da gravação da trajetória TPD;

   * - V3.9.3
     - 2026-02-11
     - | 1. A interface ServoCart() adicionou um parâmetro de eixo de extensão
       | 2. A interface SetOutputResetCtlBoxDO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 3. A interface SetOutputResetCtlBoxAO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 4. A interface SetOutputResetAxleDO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 5. A interface SetOutputResetAxleAO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 6. A interface SetOutputResetExtDO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 7. A interface SetOutputResetExtAO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 8. A interface SetOutputResetSmartToolDO() adicionou um parâmetro para recarregar o estado DO antes do reset após retomar da pausa
       | 9. Adicionada a interface GetInverseKinExaxis() para solução de cinemática inversa incluindo a posição do eixo de extensão
       
   * - V3.9.2
     - 2026-01-26
     - | 1. A interface FT_RotInsertion() adicionou um parâmetro de estratégia de tratamento quando nenhuma força/torque é detectada
       | 2. A interface LaserSensorRecordandReplay() adicionou parâmetros relacionados ao rastreamento pontual do robô
       | 3. Adicionada a interface MoveStationary()
       | 4. Adicionada a interface TCPComputeRPY()
       | 5. Adicionada a interface TCPComputeXYZ()
       | 6. Adicionada a interface TCPRecordFlangePosStart()
       | 7. Adicionada a interface TCPRecordFlangePosEnd()
       | 8. Adicionada a interface TCPGetRecordFlangePos()
       | 9. Adicionada a interface PhotoelectricSensorTCPCalibration()

   * - V3.9.1
     - 2025-12-25
     - | 1. A interface MoveL() adicionou um parâmetro de fator de escala de velocidade oacc / parâmetro de aceleração física;
       | 2. A interface MoveC() adicionou um parâmetro de fator de escala de velocidade oacc / parâmetro de aceleração física;
       | 3. A interface Circle() otimizou a descrição dos parâmetros sobre velocidade física e aceleração física;
       | 4. Adicionada uma função sobrecarregada FT_Control(), com parâmetros de limite de ativação rx, ry e coeficiente de ajuste de torque;
       | 5. Adicionada a interface SerCoderCompenParams();
   
   * - V3.9.0
     - 2025-11-26
     - | 1. A interface JointSensitivityCalibration() adicionou o retorno da linearidade das juntas j1~j6
       | 2. Adicionada a interface JointHysteresisError()
       | 3. Adicionada a interface JointRepeatability()
       | 4. Adicionada a interface SetAdmittanceParams()
       | 5. Adicionada a interface MoveToIntersectLineStart()
       | 6. Adicionada a interface MoveIntersectLine()

   * - V3.8.7
     - 2025-10-21
     - | 1. A interface FT_Control() adicionou parâmetros de massa e amortecimento
       | 2. Adicionada a interface JointSensitivityCalibration()
       | 3. Adicionada a interface JointSensitivityCollect()
       | 4. Adicionada a interface MotionQueueClear()
       | 5. Adicionada a interface GetSlavePortErrCounter()
       | 6. Adicionada a interface SlavePortErrCounterClear()
       | 7. Adicionada a interface SetVelFeedForwardRatio()
       | 8. Adicionada a interface GetVelFeedForwardRatio()
       | 9. Adicionada a interface RobotMCULogCollect()
       | 10. A estrutura de estado adicionou a contagem de instruções ServoJ e os dados da posição alvo da última instrução
       | 11. A estrutura de parâmetros da nova espiral (SpiralParam) adicionou o modo de parâmetro de velocidade e aceleração

   * - V3.8.6
     - 2025-09-19
     - | 1. A interface SetLoadCoord() adicionou um parâmetro de número de carga
       | 2. Adicionada a interface LaserTrackingLaserOnOff()
       | 3. Adicionada a interface LaserTrackingTrackOnOff()
       | 4. Adicionada a interface LaserTrackingSearchStart_xyz()
       | 5. Adicionada a interface LaserTrackingSearchStart_point()
       | 6. Adicionada a interface LaserTrackingSearchStop()
       | 7. Adicionada a interface LaserTrackingSensorConfig()
       | 8. Adicionada a interface LaserTrackingSensorSamplePeriod()
       | 9. Adicionada a interface LoadPosSensorDriver()
       | 10. Adicionada a interface UnLoadPosSensorDriver()
       | 11. Adicionada a interface LaserSensorRecord1()
       | 12. Adicionada a interface LaserSensorReplay()
       | 13. Adicionada a interface MoveLTR()
       | 14. Adicionada a interface LaserSensorRecordandReplay()
       | 15. Adicionada a interface MoveToLaserRecordStart()
       | 16. Adicionada a interface MoveToLaserRecordEnd()
       | 17. Adicionada a interface MoveToLaserSeamPos()
       | 18. Adicionada a interface GetLaserSeamPos()
       | 19. Adicionada a interface ImpedanceControlStartStop()
       | 20. Adicionada a interface GetToolCoordWithID()
       | 21. Adicionada a interface GetWObjCoordWithID()
       | 22. Adicionada a interface GetExToolCoordWithID()
       | 23. Adicionada a interface GetExAxisCoordWithID()
       | 24. Adicionada a interface GetTargetPayloadWithID()
       | 25. Adicionada a interface GetExAxisCoordWithID()
       | 26. Adicionada a interface GetCurWObjCoord()
       | 27. Adicionada a interface GetCurExToolCoord()
       | 28. Adicionada a interface GetCurExToolCoord()
       | 29. Adicionada a interface KernelUpgrade()
       | 30. Adicionada a interface GetKernelUpgradeResult()
       | 31. Adicionada a interface CustomWeaveSetPara()
       | 32. Adicionada a interface CustomWeaveGetPara()
       | 33. A estrutura de estado adicionou dados de ferramenta, peça, ferramenta externa, sistema de coordenadas do eixo de extensão e massa da carga, centro de gravidade

   * - V3.8.5
     - 2025-08-20
     - | 1. As instruções MoveL(), MoveC(), Circle() adicionaram o parâmetro velAccParamMode
       | 2. Adicionadas interfaces MoveJ(), SplinePTP(), ExtAxisSyncMoveJ() com cálculo automático de cinemática direta
       | 3. LoadTrajectoryLA() adicionou um parâmetro para ativar o interruptor de antecipação de velocidade constante
       | 4. Adicionadas interfaces MoveL(), MoveC(), Circle(), NewSplinePoint(), NewSpiral(), ExtAxisSyncMoveL(), ExtAxisSyncMoveC() com cálculo automático de cinemática inversa
       | 5. Adicionadas interfaces de controle de ventosa como SetSuckerCtrl(), GetSuckerState(), WaitSuckerState(), e a interface de estratégia de movimento síncrono SetExAxisRobotPlan()
       | 6. Adicionadas instruções de controle do modo escravo do robô como OpenLuaUpload(), GetFieldBusConfig(), FieldBusSlaveWriteDO(), FieldBusSlaveWriteAO(), FieldBusSlaveReadDI(), FieldBusSlaveReadAI(), FieldBusSlaveWaitDI(), FieldBusSlaveWaitAI()

   * - V3.8.4
     - 2025-07-17
     - | 1. A interface ExtAxisMove() adicionou o parâmetro de suavização blend
       | 2. Adicionada a interface SetFocusCalibPoint()
       | 3. Adicionada a interface ComputeFocusCalib()
       | 4. Adicionada a interface SetFocusPosition()
       | 5. Adicionada a interface FocusStart()
       | 6. Adicionada a interface FocusEnd()
       | 7. Adicionada a interface SetJointFirmwareUpgrade()
       | 8. Adicionada a interface SetCtrlFirmwareUpgrade()
       | 9. Adicionada a interface SetEndFirmwareUpgrade()
       | 10. Adicionada a interface JointAllParamUpgrade()
       
   * - V3.8.3
     - 2025-06-24
     - | 1. A interface Circle() adicionou parâmetros de porcentagem de aceleração e raio de suavização
       | 2. A interface EndForceDragControl() adicionou um parâmetro de flag de detecção de colisão do robô durante arrastagem assistida
       | 3. A interface ServoJ() adicionou um parâmetro de ID de instrução
       | 4. Adicionada a interface SetWideBoxTempFanMonitorParam()
       | 5. Adicionada a interface GetWideBoxTempFanMonitorParam()
       | 6. A estrutura de estado adicionou dados de temperatura do painel de controle e estado da corrente do ventilador
              
   * - V3.8.2
     - 2025-06-13
     - | 1. A interface WeaveSetPara() adicionou um parâmetro de ângulo de inclinação da direção da oscilação (rotação em torno do eixo X da oscilação)
       | 2. A interface WeaveChangeStart() adicionou parâmetros de número de oscilação, velocidade inicial de soldagem, velocidade final de soldagem
       | 3. A interface ExtDevSetUDPComParam() adicionou um parâmetro para estabelecer conexão automaticamente após reinicialização
       | 4. A interface SetCollisionDetectionMethod() adicionou a seleção do modo de limiar do nível de colisão
       | 5. A interface PtpFIRPlanningStart() adicionou o valor extremo do jerk uniforme da junta
       | 6. Adicionada a interface WeldingSetVoltageGradualChangeStart()
       | 7. Adicionada a interface WeldingSetVoltageGradualChangeEnd()
       | 8. Adicionada a interface WeldingSetCurrentGradualChangeStart()
       | 9. Adicionada a interface WeldingSetCurrentGradualChangeEnd()
       | 10. Adicionada a interface ArcWeldTraceAIChannelCurrent()
       | 11. Adicionada a interface ArcWeldTraceAIChannelVoltage()
       | 12. Adicionada a interface ArcWeldTraceCurrentPara()
       | 13. Adicionada a interface ArcWeldTraceVoltagePara()
       | 14. Adicionada a interface GetSmarttoolBtnState()
       | 15. Adicionada a interface ExtAxisGetCoord()
                     
   * - V3.8.1
     - 2025-04-24
     - | 1. A interface ConveyorSetParam() adicionou parâmetros de tipo de movimento de rastreamento, distância inicial de rastreamento, distância final de rastreamento
       | 2. Adicionada a interface AccSmoothStart()
       | 3. Adicionada a interface AccSmoothEnd()
       | 4. Adicionada a interface RbLogDownload()
       | 5. Adicionada a interface AllDataSourceDownload()
       | 6. Adicionada a interface DataPackageDownload()
       | 7. Adicionada a interface GetRobotSN()
       | 8. Adicionada a interface ShutDownRobotOS()
       | 9. Adicionada a interface ConveyorComDetect()
       | 10. Adicionada a interface ConveyorComDetectTrigger()
                     
   * - V3.8.0
     - 2025-02-12
     - | 1. A interface EndForceDragControl() adicionou um parâmetro de estratégia de ponto singular
       | 2. A interface ArcWeldTraceControl() adicionou um parâmetro de deslocamento
       | 3. Adicionada a interface WeaveChangeStart()
       | 4. Adicionada a interface WeaveChangeEnd()
       | 5. Adicionada a interface LoadTrajectoryLA()
       | 6. Adicionada a interface MoveTrajectoryLA()
       | 7. Adicionada a interface CustomCollisionDetectionStart()
       | 8. Adicionada a interface CustomCollisionDetectionEnd()