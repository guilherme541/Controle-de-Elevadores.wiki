'''mermaid
classDiagram
    class SistemaControle {
        -usuarios: List~Usuario~
        -elevadores: List~Elevador~
        -registroLogs: List~String~
        +autenticarUsuario(email: String, senha: String): boolean
        +monitorarElevadores(): void
        +registrarLog(acao: String): void
        +chamarElevador(andarOrigem: int, andarDestino: int): void
        +gerenciarEmergencia(tipo: String): void
        +gerarRelatorioChamadas(): void
        +verificarStatusElevadores(): void
    }

    class Usuario {
        -id: String
        -nome: String
        -email: String
        -senha: String
        -tipo: String
        -ultimoAcesso: DateTime
        -reconhecimentoFacial: Image
        +validarCredenciais(): boolean
        +alterarSenha(novaSenha: String): void
        +verificarPermissao(acao: String): boolean
        +validarAcessoVIP(andar: int): boolean
        +solicitarElevador(andarOrigem: int, andarDestino: int): void
        +visualizarStatus(): String
    }

    class Elevador {
        -id: String
        -andarAtual: int
        -status: String
        -cargaAtual: float
        -portaAberta: boolean
        -paradasProgramadas: List~int~
        -zonaAtendimento: List~int~
        -chamadas: List~Chamada~
        -displays: Map~String, String~
        +mover(andarDestino: int): void
        +controlarPorta(acao: String): void
        +verificarCarga(): boolean
        +pararEmergencia(): void
        +atualizarStatus(): void
        +processarChamada(origem: int, destino: int): void
        +configurarZoneamento(andaresMin: int, andaresMax: int): void
        +verificarAcessoVIP(usuario: Usuario, andar: int): boolean
        +atenderChamado(andarOrigem: int, andarDestino: int): void
        +atualizarDisplays(): void
        +verificarSensores(): boolean
    }

    SistemaControle "1" -- "*" Usuario
    SistemaControle "1" -- "*" Elevador
'''