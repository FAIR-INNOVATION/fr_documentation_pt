Consulta de Estado do Robô
==============================

.. toctree::
    :maxdepth: 5

Obter Posição Articular Atual (graus)
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a posição articular atual (graus)
    * @param [out] jPos Posições das seis juntas obtidas, em graus
    * @return Código de erro
    */
    int GetActualJointPosDegree(JointPos jPos);

Obter Velocidade de Feedback Articular - graus/s
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a velocidade de feedback articular - graus/s
    * @param [out] speed Velocidades das seis juntas
    * @return Código de erro
    */
    int GetActualJointSpeedsDegree(Object[] speed);

Obter Aceleração de Feedback Articular
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a aceleração de feedback articular - graus/s²
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] acc Acelerações das seis juntas
    * @return Código de erro
    */
    public int GetActualJointAccDegree(int flag, Object[] acc)

Obter Velocidade de Comando TCP - Velocidade Resultante
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a velocidade de comando TCP - velocidade resultante
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] tcp_speed Velocidade linear
    * @param [out] ori_speed Velocidade de orientação
    * @return Código de erro
    */
    public int GetTargetTCPCompositeSpeed(int flag, double tcp_speed, double ori_speed)

Obter Velocidade de Feedback TCP - Velocidade Resultante
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a velocidade de feedback TCP - velocidade resultante
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] tcp_speed Velocidade linear
    * @param [out] ori_speed Velocidade de orientação
    * @return Código de erro
    */
    public int GetActualTCPCompositeSpeed(int flag, double tcp_speed, double ori_speed)

Obter Velocidade de Comando TCP - Velocidades Componentes
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a velocidade de comando TCP - velocidades componentes
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] speed Velocidades [x, y, z, rx, ry, rz]
    * @return Código de erro
    */
    public int GetTargetTCPSpeed(int flag, Object[] speed)

Obter Velocidade de Feedback TCP - Velocidades Componentes
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a velocidade de feedback TCP - velocidades componentes
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] speed Velocidades [x, y, z, rx, ry, rz]
    * @return Código de erro
    */
    public int GetActualTCPSpeed(int flag, Object[] speed)

Obter Pose da Ferramenta Atual
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a pose da ferramenta atual
    * @param [out] desc_pos Pose da ferramenta
    * @return Código de erro
    */
    int GetActualTCPPose(DescPose desc_pos);

Obter Número do Sistema de Coordenadas da Ferramenta Atual
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o número do sistema de coordenadas da ferramenta atual
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] id Número do sistema de coordenadas da ferramenta
    * @return Código de erro
    */
    int GetActualTCPNum(int flag, int[] id)

Obter Número do Sistema de Coordenadas da Peça Atual
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o número do sistema de coordenadas da peça atual
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] id Número do sistema de coordenadas da peça
    * @return Código de erro
    */
    public int GetActualWObjNum(int flag, int[] id)

Obter Pose do Flange da Extremidade Atual
++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a pose do flange da extremidade atual
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] desc_pos Pose do flange
    * @return Código de erro
    */
    public int GetActualToolFlangePose(int flag, DescPose desc_pos)

Obter Torque Articular Atual
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o torque articular atual
    * @param [in] flag 0-bloqueante, 1-não bloqueante
    * @param [out] torques Torques das juntas
    * @return Código de erro
    */
    int GetJointTorques(int flag, Object[] torques);

Obter Tempo do Sistema
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o tempo do sistema
    * @return List[0]:int código de erro; List[1]:double t_ms em ms
    */
    List<Number> GetSystemClock();

Sincronizar Hora do Sistema com o Robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a hora atual do sistema host e a envia para o robô para sincronizar a hora do sistema (devido a limitações do sistema QNX, a precisão da sincronização é em nível de minuto)
    * @return Código de erro
    */
    public int SetRobottime()

Exemplo de Código para Sincronizar Hora do Sistema com o Robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testSetAndGetRobotTime(Robot robot) 
    {
        // 1. Obter hora antes da definição
        List<Number> resultBefore = robot.GetSystemClock();
        int retBefore = (int) resultBefore.get(0);
        
        if (retBefore == 0) {
            double t_ms = (double) resultBefore.get(1);
            System.out.println("system clock : " + t_ms);
            
            // Converter timestamp em milissegundos para DateTime (horário UTC)
            java.time.Instant instant = java.time.Instant.ofEpochMilli((long) t_ms);
            java.time.LocalDateTime utcTime = java.time.LocalDateTime.ofInstant(instant, java.time.ZoneOffset.UTC);
            System.out.println("BEFORE UTC Time   : " + 
                utcTime.format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")));
        } else {
            System.out.println("GetSystemClock failed, ret:" + retBefore);
        }

        // 2. Definir hora do robô
        int retSet = robot.SetRobotTime();
        if (retSet != 0) {
            System.out.println("SetRobotTime failed, ret:" + retSet);
            return;
        }

        // 3. Obter hora após a definição
        List<Number> resultAfter = robot.GetSystemClock();
        int retAfter = (int) resultAfter.get(0);
        
        if (retAfter == 0) {
            double t_ms_after = (double) resultAfter.get(1);
            System.out.println("system clock after: " + t_ms_after);
            
            // Converter para horário UTC
            java.time.Instant instantAfter = java.time.Instant.ofEpochMilli((long) t_ms_after);
            java.time.LocalDateTime robotTimeAfter = java.time.LocalDateTime.ofInstant(instantAfter, java.time.ZoneOffset.UTC);

            // Obter hora atual do PC (como valor esperado)
            java.time.LocalDateTime pcTimeBefore = java.time.LocalDateTime.now(java.time.ZoneOffset.UTC);

            // Truncar para nível de minuto para comparação (devido a limitações do sistema QNX, a precisão da sincronização é em nível de minuto)
            java.time.LocalDateTime pcMinute = pcTimeBefore.withSecond(0).withNano(0);
            java.time.LocalDateTime robotMinute = robotTimeAfter.withSecond(0).withNano(0);

            // Comparar consistência
            boolean isConsistent = pcMinute.equals(robotMinute);
            if (isConsistent) {
                System.out.println("Consistent     | PC time: " + 
                    pcMinute.format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")) + 
                    "  | Robot time: " + 
                    robotMinute.format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")));
            } else {
                System.out.println("[Inconsistent | PC time: " + 
                    pcMinute.format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")) + 
                    "  | Robot time: " + 
                    robotMinute.format(java.time.format.DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")));
            }
        } else {
            System.out.println("GetSystemClock failed, ret:" + retAfter);
        }
    }

Verificar se o Movimento do Robô está Concluído
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Verifica se o movimento do robô está concluído
    * @param [out] state 0-não concluído, 1-concluído
    * @return Código de erro
    */
    public int GetRobotMotionDone(int[] state)

Consultar o Comprimento da Fila de Cache de Movimento do Robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Consulta o comprimento da fila de cache de movimento do robô
    * @param [out] len Comprimento da cache
    * @return Código de erro
    */
    public int GetMotionQueueLength(int[] len)

Obter Estado de Parada de Emergência do Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o estado de parada de emergência do robô
    * @param [out] state Estado de parada de emergência, 0-não em parada de emergência, 1-em parada de emergência
    * @return Código de erro
    */
    public int GetRobotEmergencyStopState(int[] state)

Obter Estado de Comunicação entre SDK e o Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o estado de comunicação entre SDK e o robô
    * @return state Estado de comunicação, 0-comunicação normal, 1-comunicação anormal
    */
    public int GetSDKComState()

Obter Sinal de Parada de Segurança
+++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o sinal de parada de segurança
    * @param [out] si0_state Sinal de parada de segurança SI0, 0-inválido, 1-válido
    * @param [out] si1_state Sinal de parada de segurança SI1, 0-inválido, 1-válido
    * @return Código de erro
    */
    public int GetSafetyStopState(int[] si0_state, int[] si1_state)

Obter Temperatura do Driver Articular do Robô (°C)
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a temperatura do driver articular do robô (°C)
    * @param [out] temperature Temperatura
    * @return Código de erro
    */
    public int GetJointDriverTemperature(double[] temperature)

Obter Torque do Driver Articular do Robô (Nm)
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o torque do driver articular do robô (Nm)
    * @param [out] torque Torque
    * @return Código de erro
    */
    public int GetJointDriverTorque(double[] torque)

Obter Estrutura de Estado em Tempo Real do Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém a estrutura de estado em tempo real do robô
    * @return Estrutura de estado em tempo real
    */
    public ROBOT_STATE_PKG GetRobotRealTimeState()

Exemplo de Código de Consulta de Estado do Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestGetStatus(Robot robot)
    {
        List<Number> angle = new ArrayList<>();
        angle = robot.GetRobotInstallAngle();
        System.out.println("yangle:"+angle.get(1)+",zangle:"+angle.get(2));

        JointPos j_deg = new JointPos(){};
        robot.GetActualJointPosDegree(j_deg);

        Object[] jointSpeed = new Object[] { 0,0,0,0,0,0 };
        robot.GetActualJointSpeedsDegree(jointSpeed);

        Object[] jointAcc = new Object[]{0,0,0,0,0,0 };
        robot.GetActualJointAccDegree(0, jointAcc);

        double tcp_speed = 0.0;
        double ori_speed = 0.0;
        robot.GetTargetTCPCompositeSpeed(0, tcp_speed, ori_speed);

        robot.GetActualTCPCompositeSpeed(0, tcp_speed, ori_speed);

        Object[] targetSpeed = new Object[] { 0,0,0,0,0,0 };
        robot.GetTargetTCPSpeed(0, targetSpeed);

        Object[] actualSpeed = new Object[] {0,0,0,0,0,0 };
        robot.GetActualTCPSpeed(0, actualSpeed);

        DescPose tcp = new DescPose(){};
        robot.GetActualTCPPose(tcp);

        DescPose flange = new DescPose(){};
        robot.GetActualToolFlangePose(0, flange);

        int[] id = {};
        robot.GetActualTCPNum(0, id);

        robot.GetActualWObjNum(0, id);

        List<Number> jtorque = new ArrayList<>();
        jtorque = robot.GetJointTorques(0);

        List<Number> t_ms = new ArrayList<>();
        t_ms = robot.GetSystemClock();

        List<Integer> config = new ArrayList<>();
        config = robot.GetRobotCurJointsConfig();

        int motionDone = 0;
        robot.GetRobotMotionDone(motionDone);

        int[] len = {0 };
        robot.GetMotionQueueLength(len);

        int[] emergState = {0};
        robot.GetRobotEmergencyStopState(emergState);

        int comstate = 0;
        comstate = robot.GetSDKComState();

        int[] si0_state = new int[]{0}, si1_state = new int[]{0};
        robot.GetSafetyStopState(si0_state, si1_state);

        double[] temp = new double[] { 0,0,0,0,0,0 };
        robot.GetJointDriverTemperature(temp);

        double[] torque = new double[]{ 0,0,0,0,0,0 };
        robot.GetJointDriverTorque(torque);

        ROBOT_STATE_PKG pkg = new ROBOT_STATE_PKG();
        pkg = robot.GetRobotRealTimeState();

        return 0;
    }

Solução de Cinemática Inversa
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Solução de cinemática inversa
    * @param [in] type 0-pose absoluta (sistema de coordenadas base), 1-pose incremental (sistema de coordenadas base), 2-pose incremental (sistema de coordenadas da ferramenta)
    * @param [in] desc_pos Pose cartesiana
    * @param [in] config Configuração do espaço articular, [-1]-resolver com base na posição articular atual, [0~7]-resolver com base em uma configuração específica do espaço articular
    * @param [out] joint_pos Posição articular
    * @return Código de erro
    */
    int GetInverseKin(int type, DescPose desc_pos, int config, JointPos joint_pos);

Solução de Cinemática Inversa (com posição de referência)
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Solução de cinemática inversa, resolve com base na posição articular de referência especificada
    * @param [in] posMode 0-pose absoluta, 1-pose relativa - sistema de coordenadas base, 2-pose relativa - sistema de coordenadas da ferramenta
    * @param [in] desc_pos Pose cartesiana
    * @param [in] joint_pos_ref Posição articular de referência
    * @param [out] joint_pos Posição articular
    * @return Código de erro
    */
    int GetInverseKinRef(int posMode, DescPose desc_pos, JointPos joint_pos_ref, JointPos joint_pos);

Solução de Cinemática Inversa incluindo posição do eixo estendido no espaço cartesiano
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Solução de cinemática inversa incluindo posição do eixo estendido no espaço cartesiano
    * @param type 0-pose absoluta (sistema de coordenadas base), 1-pose incremental (sistema de coordenadas base), 2-pose incremental (sistema de coordenadas da ferramenta)
    * @param desc_pos Pose cartesiana
    * @param exaxis Posição do eixo estendido
    * @param tool Número da ferramenta
    * @param workPiece Número da peça
    * @param joint_pos Posição articular
    * @param config -1: solução automática, 0-7 correspondem a oito conjuntos de soluções
    * @return Código de erro
    */
    public int GetInverseKinExaxis(int type, DescPose desc_pos, ExaxisPos exaxis, int tool, int workPiece, JointPos joint_pos, int config)

Exemplo de Código de Solução de Cinemática Inversa incluindo posição do eixo estendido
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void  TestInverseKinExaxis(Robot robot)
    {
        DescPose desc=new DescPose(99.957, -0.002, 29.994, -176.569, -6.757, -167.462);
        ExaxisPos exaxis=new ExaxisPos(100.0, 0.0, 0.0, 0.0);
        JointPos jointPos =new JointPos();
        DescPose offsetPos =new DescPose();

        ROBOT_STATE_PKG pkg=robot.GetRobotRealTimeState();
        int toolnum = pkg.tool;
        int workPcsNum = pkg.user;
        robot.GetInverseKinExaxis(0, desc, exaxis, toolnum, workPcsNum, jointPos, 0);
        System.out.printf("GetInverseKinExaxis joint is %f, %f, %f, %f, %f, %f\n", jointPos.J1, jointPos.J2, jointPos.J3, jointPos.J4, jointPos.J5, jointPos.J6);

        robot.ExtAxisMove(exaxis, 100, -1);
        robot.MoveJ(jointPos, desc, toolnum, workPcsNum, 100.0, 100.0, 100.0, exaxis, -1, 0, offsetPos);

    }

Verificar se a Solução de Cinemática Inversa Existe
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Solução de cinemática inversa, verifica se há solução com base na posição articular de referência especificada
    * @param [in] posMode 0-pose absoluta, 1-pose relativa - sistema de coordenadas base, 2-pose relativa - sistema de coordenadas da ferramenta
    * @param [in] desc_pos Pose cartesiana
    * @param [in] joint_pos_ref Posição articular de referência
    * @return Código de erro List[0]:código de erro; List[1]: int hasResult 0-sem solução, 1-com solução
    */
    List<Integer> GetInverseKinHasSolution(int posMode, DescPose desc_pos, JointPos joint_pos_ref);

Obter 8 conjuntos de soluções inversas para o robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief  Obter 8 conjuntos de soluções inversas
     * @param [in] tcp_pose Pose cartesiana
     * @param [in] tool Sistema de coordenadas da ferramenta
     * @param [in] workpiece Sistema de coordenadas da peça de trabalho
     * @param [in] exPos Posição do eixo de extensão
     * @param [out] jPos Saída de 8 conjuntos de ângulos das juntas
     * @return Código de erro
     */
    public int TCFToAllJoint(DescPose tcp_pose, int tool, int workpiece, ExaxisPos exPos, JointPos[] jPos)

Exemplo de código para obter 8 conjuntos de soluções inversas para o robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestTCFToAllJoint(Robot robot)
    {
        DescPose curTcp = new DescPose(0, 0, 0, 0, 0, 0);
        int rtn = robot.GetActualTCPPose(curTcp);
        if (rtn != 0)
        {
            return rtn;
        }
        ExaxisPos exPos = new ExaxisPos(0, 0, 0, 0);

        JointPos[] allJoints = new JointPos[8];

        rtn = robot.TCFToAllJoint(curTcp, 0, 0, exPos, allJoints);
        if (rtn != 0)
        {
            return rtn;
        }

        for (int i = 0; i < 8; i++)
        {
            JointPos joint = allJoints[i];

            System.out.printf("JOINT%d: j1=%.3f, j2=%.3f, j3=%.3f, j4=%.3f, j5=%.3f, j6=%.3f\n",
                    i + 1, joint.J1, joint.J2, joint.J3, joint.J4, joint.J5, joint.J6);

            DescPose pos = new DescPose(0, 0, 0, 0, 0, 0);
            rtn = robot.GetForwardKin(joint, pos);
            if (rtn != 0)
            {
                continue;
            }

            System.out.printf("POS%d: x=%.3f, y=%.3f, z=%.3f, a=%.3f, b=%.3f, c=%.3f\n",
                    i + 1, pos.tran.x, pos.tran.y, pos.tran.z,
                    pos.rpy.rx, pos.rpy.ry, pos.rpy.rz);
        }

        return 0;
    }

Solução de Cinemática Direta
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Solução de cinemática direta
    * @param [in] joint_pos Posição articular
    * @param [out] desc_pos Pose cartesiana
    * @return Código de erro
    */
    int GetForwardKin(JointPos joint_pos, DescPose desc_pos);

Exemplo de Código de Cálculo de Cinemática Direta e Inversa do Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestInverseKin(Robot robot)
    {
        JointPos j1 = new JointPos(-11.904, -99.669, 117.473, -108.616, -91.726, 74.256);
        DescPose desc_pos1 = new DescPose(-419.524, -13.000, 351.569, -178.118, 0.314, 3.833);

        JointPos inverseRtn = new JointPos(){};

        robot.GetInverseKin(0, desc_pos1, -1, inverseRtn);
        robot.GetInverseKinRef(0, desc_pos1, j1, inverseRtn);

        int hasResut = 0;
        robot.GetInverseKinHasSolution(0, desc_pos1, j1);

        DescPose forwordResult = new DescPose(){};
        robot.GetForwardKin(j1, forwordResult);

        return 0;
    }

Consultar Dados do Ponto de Gerenciamento de Ensino do Robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Consulta os dados do ponto de gerenciamento de ensino do robô
    * @param [in] name Nome do ponto
    * @return List[0]:código de erro; List[1] - List[20]: dados do ponto double[20]{x,y,z,rx,ry,rz,j1,j2,j3,j4,j5,j6,tool,wobj,speed,acc,e1,e2,e3,e4}
    */
    List<Number> GetRobotTeachingPoint(String name);

Obter Valores de Compensação dos Parâmetros DH do Robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém os valores de compensação dos parâmetros DH do robô
    * @param dhCompensation Valores de compensação dos parâmetros DH do robô (mm) [cmpstD1, cmpstA2, cmpstA3, cmpstD4, cmpstD5, cmpstD6]
    * @return Código de erro
    */
    public int GetDHCompensation(Object[] dhCompensation)

Obter Número de Série da Caixa de Controle
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o número de série da caixa de controle
    * @param [out] SNCode Número de série da caixa de controle
    * @return Código de erro
    */
    int GetRobotSN(String[] SNCode);

Exemplo de Código de Consulta de Dados do Ponto de Gerenciamento de Ensino do Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestGetTeachPoint(Robot robot)
    {
        String name = "P1";
        List<Number> data = new ArrayList<>();
        data = robot.GetRobotTeachingPoint(name);
        System.out.println(name+" name is: "+data.get(0));
        for (int i = 0; i < 20; i++)
        {
            System.out.println("data is: "+ data.get(i+1));
        }

        int[] que_len = {0};
        int rtn = robot.GetMotionQueueLength(que_len);
        System.out.println("GetMotionQueueLength rtn is:"+rtn+", queue length is:"+ que_len[0]);

        Object[] dh = new Object[]{ 0,0,0,0,0,0 };
        int retval = 0;
        retval = robot.GetDHCompensation(dh);
        System.out.println("retval is: "+retval);

        String[] SN = new String[]{""};
        robot.GetRobotSN(SN);
        System.out.println("robot SN is "+SN[0]);
        return 0;
    }

Obter Sistema de Coordenadas da Ferramenta por ID
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: Java SDK-V3.9.8

.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o sistema de coordenadas da ferramenta por ID
    * @param [in] id Número do sistema de coordenadas da ferramenta
    * @param [out] coord Valores do sistema de coordenadas
    * @param [out] type Tipo de ferramenta: 0-ferramenta; 1-sensor
    * @param [out] install Posição de instalação: 0-extremidade do robô; 1-externa ao robô
    * @param [out] toolID ID da ferramenta
    * @param [out] loadNo Número de carga
    * @return Código de erro
    */
    int GetToolCoordWithID(int id, DescPose coord, int[] type, int[] install, int[] toolID, int[] loadNo)

Obter Sistema de Coordenadas da Peça por ID
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: Java SDK-V3.9.8

.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o sistema de coordenadas da peça por ID
    * @param [in] id Número do sistema de coordenadas da peça
    * @param [out] coord Valores do sistema de coordenadas
    * @param [out] refFrame Sistema de coordenadas de referência
    * @return Código de erro
    */
    public int GetWObjCoordWithID(int id, DescPose coord, int[] refFrame)

Obter Sistema de Coordenadas da Ferramenta Externa por ID
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: Java SDK-V3.9.8

.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o sistema de coordenadas da ferramenta externa por ID
    * @param [in] id Número do sistema de coordenadas da ferramenta externa, 20-39 correspondem aos sistemas de coordenadas de ferramentas externas 0-19
    * @param [out] coord Pose TCP da ferramenta externa fixa no robô
    * @param [out] tcoord Pose do sistema de coordenadas da peça montado na extremidade do robô
    * @return Código de erro
    */
    public int GetExToolCoordWithID(int id, DescPose coord, DescPose tcoord)

Obter Sistema de Coordenadas do Eixo Estendido por ID
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: Java SDK-V3.9.8

.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o sistema de coordenadas do eixo estendido por ID
    * @param [in] id Número do sistema de coordenadas da ferramenta externa
    * @param [out] coord Valores do sistema de coordenadas
    * @param [out] axisCoordNum Número do eixo estendido; bit0-bit3 correspondem aos eixos estendidos 1-4; por exemplo, valor axisCoordNum 3 corresponde aos eixos estendidos [1, 2]
    * @param [out] calibFlag Flag de calibração; 0-não calibrado; 1-calibrado
    * @return Código de erro
    */
    public int GetExAxisCoordWithID (int id, DescPose coord, int[] axisCoordNum, int[] calibFlag)

Obter Sistema de Coordenadas da Ferramenta Atual
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief Obtém o sistema de coordenadas da ferramenta atual
     * @param [out] coord Valores do sistema de coordenadas
     * @return Código de erro
     */
    public int GetCurToolCoord(DescPose coord)

Obter Sistema de Coordenadas da Peça Atual
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief Obtém o sistema de coordenadas da peça atual
     * @param [out] coord Valores do sistema de coordenadas
     * @return Código de erro
     */
    public int GetCurWObjCoord(DescPose coord)

Obter Sistema de Coordenadas da Ferramenta Externa Atual
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief Obtém o sistema de coordenadas da ferramenta externa atual
     * @param [out] coord Valores do sistema de coordenadas
     * @return Código de erro
     */
    public int GetCurExToolCoord(DescPose coord)

Obter Sistema de Coordenadas do Eixo Estendido Atual
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief Obtém o sistema de coordenadas do eixo estendido atual
     * @param [out] coord Valores do sistema de coordenadas
     * @return Código de erro
     */
    public int GetCurExAxisCoord(DescPose coord)

Exemplo de Código de Sistemas de Coordenadas e Carga do Robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestCoord(Robot robot)
    {
        int id = 1;
        DescPose toolCoord = new DescPose();
        DescPose extoolCoord = new DescPose();
        DescPose exworkpieceCoord = new DescPose();
        DescPose wobjCoord = new DescPose();
        DescPose exAxisCoord = new DescPose();
        int[] type = new int[1];
        int[] install = new int[1];
        int[] toolID = new int[1];
        int[] loadNo = new int[1];
        robot.GetToolCoordWithID(id, toolCoord, type, install, toolID, loadNo);
        System.out.printf("GetToolCoordWithID %d, %f %f %f %f %f %f,  type = %d, install = %d, toolID = %d, loadNo = %d\n", id,
            toolCoord.tran.x, toolCoord.tran.y, toolCoord.tran.z,
            toolCoord.rpy.rx, toolCoord.rpy.ry, toolCoord.rpy.rz, type[0], install[0], toolID[0], loadNo[0]);
        int[] refFrame = new int[1];
        robot.GetWObjCoordWithID(id, wobjCoord, refFrame);
        System.out.printf("GetWObjCoordWithID %d, %f %f %f %f %f %f, refFrame = %d\n", id,
            wobjCoord.tran.x, wobjCoord.tran.y, wobjCoord.tran.z,
            wobjCoord.rpy.rx, wobjCoord.rpy.ry, wobjCoord.rpy.rz, refFrame[0]);


        robot.GetExToolCoordWithID(21, extoolCoord, exworkpieceCoord);
        System.out.printf("GetExToolCoordWithID %d, %f %f %f %f %f %f\n", id,
            extoolCoord.tran.x, extoolCoord.tran.y, extoolCoord.tran.z,
            extoolCoord.rpy.rx, extoolCoord.rpy.ry, extoolCoord.rpy.rz,
            exworkpieceCoord.tran.x, exworkpieceCoord.tran.y, exworkpieceCoord.tran.z,
            exworkpieceCoord.rpy.rx, exworkpieceCoord.rpy.ry, exworkpieceCoord.rpy.rz);

        int[] axisCoordNum = new int[1];
        int[] calibFlag = new int[1];
        robot.GetExAxisCoordWithID(id, exAxisCoord, axisCoordNum, calibFlag);
        System.out.printf("GetExAxisCoordWithID %d, %f %f %f %f %f %f, axisCoordNum = %d, calibFlag = %d\n", id,
            exAxisCoord.tran.x, exAxisCoord.tran.y, exAxisCoord.tran.z,
            exAxisCoord.rpy.rx, exAxisCoord.rpy.ry, exAxisCoord.rpy.rz, axisCoordNum[0], calibFlag[0]);

        double[] weight = new double[1];
        DescTran cog = new DescTran();
        robot.GetTargetPayloadWithID(id, weight, cog);
        System.out.println("GetTargetPayload is " + weightT.get(0) + " cogT is  " + cogT.x + "  " + cogT.y + "  " + cogT.z);
        robot.GetCurToolCoord(toolCoord);
        System.out.printf("GetCurToolCoord %f %f %f %f %f %f\n",
            toolCoord.tran.x, toolCoord.tran.y, toolCoord.tran.z,
            toolCoord.rpy.rx, toolCoord.rpy.ry, toolCoord.rpy.rz);
        robot.GetCurWObjCoord(wobjCoord);
        System.out.printf("GetCurWObjCoord %f %f %f %f %f %f\n",
            wobjCoord.tran.x, wobjCoord.tran.y, wobjCoord.tran.z,
            wobjCoord.rpy.rx, wobjCoord.rpy.ry, wobjCoord.rpy.rz);
        robot.GetCurExToolCoord(extoolCoord);
        System.out.printf("GetExToolCoordWithID %f %f %f %f %f %f\n",
            extoolCoord.tran.x, extoolCoord.tran.y, extoolCoord.tran.z,
            extoolCoord.rpy.rx, extoolCoord.rpy.ry, extoolCoord.rpy.rz);
        robot.GetCurExAxisCoord(exAxisCoord);
        System.out.printf("GetCurExAxisCoord %f %f %f %f %f %f\n",
            exAxisCoord.tran.x, exAxisCoord.tran.y, exAxisCoord.tran.z,
            exAxisCoord.rpy.rx, exAxisCoord.rpy.ry, exAxisCoord.rpy.rz);
        DescTran cogT = new DescTran();
        List<Number> weightT = robot.GetTargetPayload(0);
        robot.GetTargetPayloadCog(0, cogT);
        System.out.printf("GetTargetPayload %f %f %f %f\n", weightT.get(0),
            cogT.x, cogT.y, cogT.z);
        DescPose coordSet = new DescPose(0, 1, 2, 3, 4, 5);
        robot.SetToolCoord(1, coordSet, 0, 0, 1, 0);
        robot.SetWObjCoord(1, coordSet, 0);
        robot.SetLoadWeight(1, 1.3);
        cog.x = 10;
        cog.y = 20;
        cog.z = 30;
        robot.SetLoadCoord(1, cog);
        DescPose etcp = new DescPose(0, 0, 100, 0, 0, 0);
        DescPose etool = new DescPose(0, 0, 50, 0, 0, 0);
        int rtn = robot.SetExToolCoord(21, etcp, etool);
        System.out.printf("SetExToolCoord rtn is %d\n", rtn);
        robot.ExtAxisActiveECoordSys(1, 1, coordSet, 1);
        return 0;
    }

Obtenção do modelo de compensação DH do robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém o modelo de compensação DH do robô
    * @param [out] mode 0-DH1.0; 1-DH2.0
    * @return Código de erro
    */
    public int GetDHCompenMode(int[] mode)

Obtenção dos parâmetros DH2.0 do robô
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief Obtém os parâmetros DH2.0 do robô
    * @param [out] d Deslocamento do elo (mm)
    * @param [out] a Comprimento do elo (mm)
    * @param [out] alpha Ângulo de torção do elo (°)
    * @param [out] beta Ângulo de deflexão do elo (°)
    * @param [out] theta Posição zero da junta (°)
    * @return Código de erro
    */
    public int GetDHAllParam(double[] d, double[] a, double[] alpha, double[] beta, double[] theta)

Exemplo de código para obter o modelo de compensação DH e os parâmetros DH2.0 do robô
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestGetRobotDHParam(Robot robot)
    {
        int[] compenMode = new int[]{0};
        robot.GetDHCompenMode(compenMode);
        System.out.printf("GetDHCompenMode %d%n", compenMode[0]);
        if (compenMode[0] == 0)
        {
            Object[] dh = new Object[6];
            int retval = 0;
            retval = robot.GetDHCompensation(dh);
            System.out.println("retval is: " + retval);
            System.out.println("dh is: " + dh[0] + " " + dh[1] + " " + dh[2] + " "
                    + dh[3] + " " + dh[4] + " " + dh[5]);
        }
        else if (compenMode[0] == 1)
        {
            double[] d = new double[6];
            double[] a = new double[6];
            double[] alpha = new double[6];
            double[] beta = new double[6];
            double[] theta = new double[6];
            robot.GetDHAllParam(d, a, alpha, beta, theta);
            System.out.printf("GetDHAllParam d   %f %f %f %f %f %f%n",
                    d[0], d[1], d[2], d[3], d[4], d[5]);
            System.out.printf("GetDHAllParam a   %f %f %f %f %f %f%n",
                    a[0], a[1], a[2], a[3], a[4], a[5]);
            System.out.printf("GetDHAllParam alpha   %f %f %f %f %f %f%n",
                    alpha[0], alpha[1], alpha[2], alpha[3], alpha[4], alpha[5]);
            System.out.printf("GetDHAllParam beta   %f %f %f %f %f %f%n",
                    beta[0], beta[1], beta[2], beta[3], beta[4], beta[5]);
            System.out.printf("GetDHAllParam theta   %f %f %f %f %f %f%n",
                    theta[0], theta[1], theta[2], theta[3], theta[4], theta[5]);
        }

        robot.Sleep(1000);
        
        return 0;
    }    