# AURA CAMERA
## Especificação mestra portátil — contexto, produto, engenharia e retomada FSDI

**Revisão:** 0.3.0-candidata · **Data:** 29/11/2026 (horário do Brasil) · **Método:** FSDI v3.3 · **Papel:** arquiteto de software e editor de especificações, não implementador.  
**Estado:** retorno disciplinado da Etapa 10 à Etapa 2; validação da descoberta (Etapa 3) não liberada. Documento de continuidade e requisitos consolidados, não System Spec/Technical Spec aprovadas nem handoff de implementação.  
**Alvo:** Redmi Note 14 4G, modelo 24117RN76L (tanzanite), uso exclusivamente pessoal.  
**Baseline de qualidade:** SGCam 8.5.300 V24 + Aura Estilos 2.1 + sete LUTs originais da coleção 2.0, aprovada esteticamente pelo operador nas amostras internas.  
**Regra de ouro:** conservar essa qualidade é mais importante que concluir um aplicativo próprio. Se a troca de motor ou a integração reduzir a qualidade, manter a solução atual. Não há obrigação de migrar.

---

## 0. Como utilizar este pacote em outra conversa

Este é o ponto de entrada único. O arquivo ZIP que o contém preserva a especificação e os artefatos binários que não podem ser reconstruídos fielmente a partir de prosa. Leia este Markdown primeiro; abra os anexos sob demanda. Se o serviço não interpretar ZIP, extraia-o localmente e anexe este documento e os arquivos relevantes. Não é necessário recuperar o histórico da conversa anterior para entender o objetivo, o estado e os bloqueios. É necessário acesso aos arquivos exatos para reproduzir o look; a descrição verbal nunca substitui a tabela LUT.

**Instrução de retomada ao próximo arquiteto:** adote esta revisão como registro de intenção e mudança mais recente; preserve fatos e decisões anteriores compatíveis; leia os artefatos históricos somente como evidência, não como autorização vigente. Verifique `MANIFESTO_SHA256.txt`. Não execute implementação, não crie um APK, não envie tarefa de construção do produto ao Codex até que as decisões estruturais estejam fechadas e os gates correspondentes aprovados. Se não tiver acesso ao FSDI instalado, siga a separação de papéis, estados, decisões e bloqueios registrada neste documento, sem alegar certificação de conformidade integral com um Core não lido. O operador não é desenvolvedor; reduza ao mínimo a carga de testes manuais. Investigue a tecnologia e só pergunte sobre preferências que mudem de fato o produto ou os critérios de aceitação.

**Ordem de precedência interna:** intenção explícita atual e invariantes de segurança/fidelidade → decisões fechadas desta revisão → evidências verificadas → propostas experimentais marcadas → documentos históricos. A precedência normativa do FSDI continua aplicável (Core e políticas especializados superiores aos adaptadores). Nenhum texto deste pacote substitui o Core. O arquivo histórico v0.2 não deve disparar implementação automaticamente.

**Mapa:** partes I–III = estado, descoberta, requisitos candidatos; parte IV = investigação de engenharia, não arquitetura congelada; parte V = protocolos de qualidade e validação; parte VI = governança, mudança, riscos, continuidade; anexos = referência reprodutível.

# Parte I — Histórico, intenção e evidências

## 1. Problema original e produto pretendido

O operador possui um Redmi Note 14 4G. A câmera frontal nativa frequentemente gera, na percepção do operador e nas fotos apresentadas, uma aparência lavada, esbranquiçada, pouco profunda, suave demais, com baixa riqueza cromática e controle tonal insuficiente. A motivação é melhorar a fotografia cotidiana sem comprar um aparelho premium. O objetivo não é simplesmente aumentar megapixels, colocar um filtro saturado em qualquer imagem ou criar uma câmera repleta de controles profissionais. É melhorar a **qualidade percebida e a consistência do sistema inteiro**: exposição, cor, detalhe, ruído, contraste, realces, sombras, movimento, prévia, salvamento e ergonomia.

A referência inicial de qualidade foi um par de selfies: uma da câmera nativa e uma transformada por ChatGPT. O operador aprovou a aparência final mais rica, definida e natural. O resultado de uma ferramenta generativa, porém, pode reconstruir elementos e não prova que os detalhes estavam no sensor. O produto deve preservar a realidade, não emular geração de conteúdo. A referência atual mais forte é a SGCam realmente usada no aparelho, porque mostra um ganho percebido já alcançável com seu hardware. Apple (iPhone), Google Pixel e Samsung Galaxy são referências de experiência e linguagem visual; não há obrigação de replicar internamente tecnologia proprietária nem alegação de equivalência a um modelo específico de iPhone.

O objetivo ampliado é um aplicativo Android único, bonito, simples, responsivo e autônomo, com fotografia, retrato, noturno, Ultra HD condicional, zoom, vídeo, estilos ao vivo, fotos em movimento, galeria/editor e integração ao Android dentro das APIs oficiais. O usuário quer a experiência de uma câmera de smartphone premium e vídeos com estética cinematográfica, não operar um software de laboratório. A IA local é agora complementar, sobretudo para recuperar esteticamente fotografias ruins já tiradas. A versão de produção deve funcionar sem conexão de rede nas funções essenciais, sem conta, publicidade, assinatura ou serviço de terceiros obrigatório. Qualquer recurso remoto futuro dependerá de nova decisão explícita.

## 2. Linha do tempo e lições que não podem ser perdidas

| Marco | Evidência/resultado | Consequência atual |
|---|---|---|
| Descoberta inicial, 28/11 | Definição de câmera fotográfica, especializada em um dispositivo, offline; inventário Camera2 Info | Preservar requisitos úteis; escopo foto-only foi superado pela intenção nova. |
| Aura Lab A | Relato do Codex: PR #1, revisão cb6ebd0, CI verde, 15 testes JVM, lint sem erros e 5 avisos; APK debug e validação em emulador | Não equivalem à validação visual física; PR/commit não reinspecionados nesta revisão. APK relatado com SHA-256 cb9b93c9738face5d793c83b5a35d9d9ac46a86f9b1de754418d3941f82d628b; artefato relatado como expirando 13/12/2026. Não presumir que esteja disponível. |
| Coleta física | Duas exportações de laboratório, sem imagens, uma sessão guiada com 226 registros e 486 quadros | Evidência de aquisição e diagnósticos; não demonstra qualidade fotográfica. |
| Primeiro Aura Camera | Operador rejeitou fotos: cor lavada, melhoria imperceptível; interface não atendia ao produto | Não aceitar compilação ou quantidade de algoritmos como sucesso. Reaproveitar apenas código que passe auditoria posterior. |
| Teste comparativo | Ordem informada: GCam sem preset, câmera nativa, SGCam com TrueShot, Aura Camera; selfie e dois brinquedos | SGCam/TrueShot ofereceu alternativa promissora; não foi ensaio controlado. |
| Aura Color experimental, Clean e Vivid | Ajustes em XML; aprovação parcial da aparência, preocupação com granulação e prévia | Arquivos históricos preservados quando disponíveis; não são a baseline final. |
| Aura Estilos 1.0 | Sete XMLs independentes; estilos coloridos excessivamente semelhantes; monocromático distinguível | Rejeitada como solução final de estilos; diferenças precisam ser claras. |
| Aura Estilos 2.0 | Sete LUTs 3D PNG, usados sobre configuração Natural; formatos e caminho confirmados pela própria UI | Preservar os sete arquivos originais, não gerar substitutos aproximados. |
| Aura Estilos 2.1 | XML único, 7 perfis por módulo, botão PRFL; operador aprovou as fotos de retrato com diferenças marcantes | Baseline estética protegida. Não confundir aprovação do uso observado com certificação de todas as lentes/modos. |
| Vídeo SGCam | Operador relata superexposição e granulação colorida intensa, filtros sem efeito em vídeo; XML registra 1080p/60 | Problema aberto; comparar 30 e 60 FPS e app nativo; não atribuir causalidade sem ensaio. |
| Comparação com iPhone de amigo | Preferência do operador pelas próprias fotografias Aura 2.1 | Evidência subjetiva válida da satisfação, não superioridade técnica universal. |
| Nova direção | Estudar Photon Camera de bjzhou e SGCam; aplicativo próprio completo; preservar baseline acima de tudo | Mudança estrutural/evolutiva. Reabrir descoberta, não implementar. |

Não reproduzir o erro histórico de pedir dezenas ou centenas de amostras com nomes codificados ao operador: a ferramenta deve orientar, rotular e agrupar automaticamente. O operador relatou não conseguir reconhecer RAW/JPEG ou frontal/traseira em uma lista de 226 capturas. A comparação visual deve exigir poucos passos simples e nenhum ajuste manual avançado.

## 3. Inventário verificável do dispositivo

Fonte primária: `evidencias/camera2info-Redmi_24117RN76L.txt` (Camera2 Info 1.07); `evidencias/lab/` contém exportações posteriores. Capturas anteriores do aparelho informaram Android 15, HyperOS 2.0.210.0.VOGMIXM, kernel Linux 5.10.236, patch 2026-01-01, 8 GB RAM física + 4 GB expansão, 256 GB armazenamento (91,7 GB disponíveis na ocasião). Esses valores são históricos, consultar novamente no aparelho. Expansão de RAM não equivale a RAM física. SoC MediaTek Helio G99-Ultra (até 2,2 GHz), GPU Mali-G57 MC2; a Xiaomi anuncia sensor principal 108 MP, frontal 20 MP, macro e profundidade 2 MP [S01]. Não inferir acesso RAW de 108/20 MP, GPU/NPU específica habilitada nem vídeo 4K.

| Capacidade declarada Camera2 | Traseira principal ID 0 | Frontal principal ID 1 |
|---|---|---|
| Nível | LEVEL_3 | LEVEL_3 |
| RAW máximo observado | 4000×3000, 12 MP | 2592×1944, 5,04 MP |
| Burst, sensor manual, pós-processamento manual, YUV reprocessing | Declarados | Declarados |
| ISO declarado | 50–6400; analógico máx. 1280 | 100–1600; analógico máx. 160 |
| Tempo de exposição declarado | 100 µs–30 s | 100 µs–400 ms |
| Abertura/focal | f/1.7 / 5,24 mm | f/2.2 / 2,23 mm |
| CFA / níveis estáticos | GBRG (2); preto 64, branco 1023 | BGGR (3); preto 64, branco 1023 |
| Foco/flash/OIS | AF / físico / não | fixo / não / não |
| Zoom declarado | razão 1–10, digital | razão 1–10, digital |
| AE compensation | ±4 EV em passos 1/6 EV | idem |

Linhas de referência do inventário: 5–25, 53–133, 609–623, 660–734. Metadados declarados podem divergir da realidade. O Lab registrou casos de ISO fora da faixa; não calibrar ruído cegamente pelo ISO informado. IDs 2 e 3 aparecem na UI SGCam como módulos traseiros adicionais, mas isso não comprova acesso funcional, nem natureza óptica, nem equivalência ao ID de outro aplicativo. Descobrir por características e orientação a cada sessão, mapear físico/lógico, exibir apenas o que funcionar e não chamar zoom digital de lente óptica. A especificação comercial da Xiaomi anuncia 1080p30/60 na traseira e 1080p30 na frontal; suporte em APIs de terceiros e simultaneidade de streams a validar [S01]. O tempo mínimo de quadro declarado não é FPS sustentado. Camera2 RAW_SENSOR usa 16 bits de armazenamento por amostra; white level 1023 não implica dez stops úteis de dinâmica.

### 3.1 Aura Lab: evidência física, não certificação

Foram verificados os hashes declarados dos cinco arquivos de dados de cada ZIP de sessão. Sessão inicial: 7 registros, 6 quadros, sem amostras. Sessão guiada: 226 registros, 486 quadros, zero amostras exportadas; `runs.csv`: 214 CONCLUIDO, 8 PARCIAL, 3 CANCELADO, 1 FALHOU. O resumo do roteiro informa verificações concluídas, inclusive casos esperados de erro/recuperação; não significa 226 capturas bem-sucedidas. E03a tem parciais por clipping ou ausência de nível branco; há ISO reportado fora do intervalo. Anterior handoff v0.2 registra medianas aproximadas de aquisição RAW de 3 quadros de 1,07 s traseira e 0,93 s frontal; 8 quadros de 5,95 s e 2,58 s respectivamente. São valores históricos daquele caminho do laboratório, não previsões de latência de produção, e requerem reanálise das definições antes de uso normativo. Nenhuma amostra RAW foi disponibilizada junto aos relatórios; avaliação de cor/ruído baseada em arquivos brutos permanece pendente. Não reexecutar toda a bateria sem razão: usar os dados existentes e apenas testes direcionados para fechar decisões.

## 4. Baseline protegida: Aura Estilos 2.1 (AURA-REF-002)

O anexo `baseline/` contém o XML aprovado, os sete PNGs byte a byte da coleção 2.0, o arquivo Natural anterior, o XML exportado pelo operador e o TrueShot inicial para rastreabilidade. O XML final é um mapa Android SharedPreferences de 1621 entradas únicas, parseado sem erro. Foram conferidos os quatro módulos (sufixos 0–3), sete nomes e sete arquivos por módulo: 28 associações registradas. Chaves observadas: `pref_profile_count_options_key_{camera}=7`; `pref_lib_profile_selection_key_{camera}=1`; `pref_lib_custom_profile_name_key_p{perfil}_{camera}`; `pref_load_lut_key_p{perfil}_{camera}`; `pref_show_profile_button_key=1`; `pref_lut_intensity_key=1.0`; `pref_qjpg_key=100`; `pref_videoFrameWidth_key=1920`; `pref_videoFrameHeight_key=1080`; `pref_videoFrameRate_key=60`. Estes são fatos do XML, não contrato de API da SGCam nem prova de execução de todos os valores. Não reescrever hexadecimais internos sem compreender a semântica; o mapa contém parâmetros de engenharia específicos da build.

**Instalação de referência (já usada pelo operador):** manter SGCam 8.5.300 V24 instalada, copiar os sete PNG para `/SGCAM/8.5.300/LUT/`, o XML para `/SGCAM/8.5.300/XML/`, importar com Skip lens keys desativado. PRFL seleciona perfil rapidamente. Não importar XMLs de estilos 1.0 sobre a baseline (evitar duplicar transformações). Não trocar APK/variante sem backup. Versão/variante exata do pacote e hash do APK instalado não foram coletados nesta revisão; fechar em R01. O APK proprietário não está neste arquivo e não será redistribuído. O Natural pode já conter correção cromática da base; remover LUT não equivale ao Natural aprovado.

### 4.1 Catálogo normativo dos sete estilos (nomes e ordem)

| ID estável | Nome apresentado | Intenção visual | Contrato de preservação |
|---|---|---|---|
| A01 | Natural | Cores naturais, vivas, contraste equilibrado, brancos sem aspecto lavado, pretos densos, pele crível | Padrão de captura; não neutro sem tratamento nem HDR excessivamente plano. |
| A02 | Vívido | Cor mais rica, principalmente objetos, vegetação e roupas; contraste e brilho com energia | Evitar clipping de saturação, pele laranja e perda de diferenças entre tons próximos. |
| A03 | Suave | Contraste menor, transições delicadas, cores discretas, estética leve | Não reintroduzir névoa cinza nem apagamento da textura. |
| A04 | Dramático | Contraste claramente mais intenso, sombras profundas e médios tons densos, aspecto expressivo | Não esmagar detalhe de sombras de forma indiscriminada; rostos legíveis. |
| A05 | Dramático Quente | Drama + viés dourado/âmbar, quente imediatamente reconhecível | Preservar intenção artística, não impor amarelo a tudo nem tornar pele artificial. |
| A06 | Dramático Frio | Drama + viés azul/frio nítido | Baseline atual tende a violeta; eventual ajuste a ciano e menor violeta só em variante comparada, sem substituir o aprovado. |
| A07 | Monocromático | Preto e branco contrastado com separação de tons e textura | Ausência efetiva de cor; não simples borrão cinza. |

Os sete PNGs são LUTs RGB 3D com 64 níveis por canal, atlas de 512×512 em 8×8 blocos (descrição do README original, dimensões verificadas no empacotamento). Isso é um mapeamento determinístico de cor/tom, não uma imagem-filtro de sobreposição, modelo neural, processo HDR, denoise, sharpening ou correção espacial. O algoritmo de leitura deve validar ordem dos eixos, orientação, sampling, espaço de cor, faixa e interpolação. Não pressupor que suporte PNG no Photon equivale a este layout. Usar comparação com leitura de referência; se precisar converter para `.cube`, validar equivalência numérica e visual antes de adoção. Os nomes em português são obrigatórios; versão/metadados técnicos invisíveis ao usuário cotidiano. A eventual versão refinada não pode apagar os arquivos atuais.

**Por que a mesma LUT não basta:** a aparência observada resulta da captura e fusão HDR+, AWB, calibração do sensor, tone mapping, nitidez/denoise e aplicação da LUT. A cadeia anterior à LUT pode produzir RGBs muito diferentes. Aplicar o mesmo arquivo sobre JPEG nativo ou vídeo não garante a mesma aparência. A baseline protege a cadeia inteira, não apenas o filtro. A exposição, contraste e saturação percebidos dependem da cena.

### 4.2 Amostras visuais e o que demonstram

`referencia_visual/` preserva duas selfies da câmera original e sete exemplos de retrato aprovados na ordem de perfis registrada na conversa; são arquivos pessoais enviados pelo operador, não dados de treinamento, não divulgar nem fazer upload automático. Os nomes indicam ordem e interpretação, não metadados autenticados. A ordem dos perfis foi inferida da sequência aprovada e da enumeração XML, deve ser confirmada se usada como ground truth. Comparar: pretos do cabelo/estampa, contornos das letras, tons vermelhos da camiseta, realces faciais, equilíbrio da parede e desfoque de fundo. A câmera nativa aparece mais lavada e suave; as imagens SGCam apresentam mais profundidade e microcontraste. Natural/ Vívido/ Suave têm separação visível, quente e frio são claramente distintos, mono é contrastado. Alguns realces e sombras permanecem agressivos. Não atribuir textura da pele necessariamente a ruído nem eliminar marcas reais. O par com iPhone em ambiente diferente não permite ranking técnico; os arquivos do amigo e familiares não são necessários e não foram incluídos. Para verificação futura, construir conjunto controlado de objetos e cenas autorizado pelo operador, em vez de usar fotos pessoais indiscriminadamente.

# Parte II — Intenção fechada, escopo e requisitos funcionais candidatos

## 5. Princípios inegociáveis

1. Qualidade da fotografia não regressiva em relação à SGCam + Aura 2.1; preferência do operador é gate real. Se não houver paridade, não substituir a SGCam. O produto não é aprovado pela estética da interface isoladamente.
2. Fidelidade material: não inventar, adicionar, apagar ou deformar objetos, rostos, letras, cabelo, marcas, gotas, texturas ou detalhes. Correção cromática e tonal legítima; bokeh explícito em Retrato permitido, conservando imagem sem efeito quando possível. Não aplicar embelezamento facial, mudança de cor de pele ou reconstrução generativa por padrão.
3. Fotografia e vídeo automáticos com acabamento consistente; controles técnicos não são pré-requisito do usuário. Usar técnicas maduras e reaproveitar software legalmente, em vez de reimplementar tudo por ambição.
4. Offline essencial; sem backend, conta, anúncios, telemetry remota ou upload automático. IA local opcional; não permitir que a falta de modelo impeça captura.
5. Dispositivo específico, não maximizar compatibilidade genérica; não prejudicar HyperOS nem exigir root/desbloqueio de bootloader, permissões de sistema, bypass de segurança ou ROM modificada.
6. Prévia rápida e representativa, capturas recuperáveis, aplicativo leve e responsivo. Processar após capturar quando possível; não exigir que o usuário segure a câmera após confirmação de fim de aquisição, salvo modo que indique necessidade.
7. Design inspirado em câmeras premium (iPhone, Pixel, Samsung), sem copiar marca, ícones proprietários ou pretender ser app oficial. UX em pt-BR, estilo simples e consistente.

## 6. Escopo por entregas (proposta a validar, não cronograma aprovado)

A V1 antiga foto-only perde validade como release final do produto. Nova intenção do operador exige uma experiência única com fotos, vídeo e movimento. É válido produzir uma **V1 parcial interna** para validação, com nome explícito e sem substituir a referência; não entregar uma câmera de fotos limitada chamando-a de V1 completa. V1 pública não é objetivo (uso pessoal).

| Capacidade | Classificação proposta | Regra de release |
|---|---|---|
| Fotos frontal e traseira, Natural e sete estilos, paridade visual | ESSENCIAL | Bloqueia adoção. |
| Preview com estilo e controle de luz/ruído, seletor rápido | ESSENCIAL | Bloqueia adoção cotidiana; não exigir igualdade pixel a pixel com fusão. |
| Vídeo frontal/traseira, áudio opcional, estilos aplicados na gravação | ESSENCIAL | Bloqueia produto unificado. |
| Redução de ruído cromático/temporal, estabilidade e cor em vídeo | ESSENCIAL | Bloqueia adoção em vídeo; comparar câmera nativa. |
| Foto em movimento interoperável | ESSENCIAL no produto alvo | Não sacrificar foto estática; modo condicional até validação. |
| Retrato, Noturno, Ultra HD, zoom | ESSENCIAL como intenção anterior; Ultra HD condicionado ao hardware | Modos sem suporte não podem ser simulados; escopo mínimo exato de release a confirmar. |
| Galeria/editor não destrutivo, reaplicar estilos, importar | ESSENCIAL na experiência pretendida | Fluxo mínimo edição/revisão, escopo completo a fechar. |
| Flash, temporizador, grade, proporção, foco/exposição por toque | ESSENCIAL quando suportado | Mostrar apenas capacidades reais; frontal foco fixo. |
| Vídeo cinematográfico com gradação; estabilização | ESSENCIAL como estética/qualidade, dependente de teste | Não confundir com vídeo de profundidade Apple. |
| Vídeo com bokeh e tracking de foco, modo manual avançado, log/HDR de exibição | DEPENDENTE_DE_APRENDIZADO / ADIADA_POR_RISCO_VALIDACAO | Não necessários para validar look do vídeo SDR, confirmar expectativa antes de incluir em V1. |
| IA local de aprimoramento posterior | CONVENIENCIA / EXPANSAO_FUTURA | Prioridade após foto/vídeo/preview/motion, pode ser removível. |
| Câmera padrão, atalhos bloqueados, WhatsApp | DEPENDENTE_DE_APRENDIZADO | Melhor integração legítima possível; não prometer controle de apps de terceiros. |
| Outros aparelhos, root, cloud obrigatório, rede social, monetização | FORA_DE_ESCOPO | Não implementar. |

## 7. Atores, dados e permissões

**Operador:** único usuário do app, decide estética, dispara, grava, revisa, exporta, exclui e altera preferências. Não precisa conhecer ISO, Libpatcher, curva gamma, IDs de sensor ou formato de LUT. **Sistema Android:** concede/revoga permissões e gerencia câmera, microfone, storage e lifecycle. **Arquiteto:** controla decisões, riscos, specs e gates. **Implementador externo (Codex):** implementa somente fases autorizadas; entrega evidências, não toma decisão estrutural. **Revisor:** avalia resultados e licenças, sem acesso a fotos pessoais não autorizadas. Nenhuma identidade remota, sessão de login ou RBAC para um único usuário.

| Operação | Permissão/autoridade | Falha/negativa esperada |
|---|---|---|
| Abrir sensor e capturar | CAMERA concedida em uso | Explicação breve, ação para configurações, editor ainda funciona; sem loop de solicitações. |
| Gravar áudio | RECORD_AUDIO apenas quando necessário | Vídeo silencioso claramente sinalizado, sem gravação oculta; escolha explícita. |
| Salvar mídia própria | API pública MediaStore/armazenamento app | Falha explícita, dados temporários recuperáveis quando possível. |
| Importar foto ou LUT do usuário | Photo Picker / SAF com URI autorizada | Cancelamento seguro; validar conteúdo/tamanho; sem acesso a toda galeria por padrão. |
| Compartilhar/exportar | Ação explícita, URI temporária | Nada é enviado automaticamente; se cancelar manter original. |
| Localização | Não necessária ao núcleo | Não solicitar por padrão; EXIF GPS somente decisão futura explícita. |
| Rede | Não necessária ao núcleo | Auditar e excluir telemetria/chamadas de upstream; se recurso opcional online aprovado depois, isolamento. |

Entidades conceituais: dispositivo/versão de firmware; câmera lógica/física; perfil Aura estável e versão; calibração por câmera/rota; sessão de câmera; job de captura; original persistido; renderização; gravação; par Motion Photo; receita de edição; preferência local; evidência diagnóstica. Identificadores locais sem IMEI/serial; datas e timestamps em unidades explícitas; orientação, espelhamento e versão da transformação preservados. Não gravar reconhecimento de identidade nem usar rostos para personalização.

## 8. Requisitos funcionais rastreáveis (candidatos à System Spec)

Legenda: E = essencial; C = conveniência; X = experimental/condicional. Origens: U = desejo explícito do operador; H = histórico compatível; A = contrato de engenharia proposto. A tabela não substitui fechamento da Etapa 3. Aceite é observável, limites numéricos no §20 são propostas.

| ID | Prioridade/origem | Comportamento esperado e aceite básico |
|---|---|---|
| RF01 | E/U | Abrir no modo Foto com Natural ou último estilo conforme política a confirmar; visor funcional sem rede, toque no obturador gera foto revisável. |
| RF02 | E/U | Alternar frontal/traseira por um toque, preservar estilo sem trocar XML; adaptar calibração; não deixar preview anterior ou invertido incorretamente. |
| RF03 | E/U | Sete estilos A01–A07 nativos, nomes em português, ordem estável, sem arquivos importados manualmente no uso comum. |
| RF04 | E/U | Seletor circular/carrossel rotativo, miniaturas representativas e nome ativo; deslizar/tocar escolhe e mostra efeito imediatamente; fechar sem disparo acidental. |
| RF05 | E/U | Estilo aplicado automaticamente à foto final, ao preview e à gravação; processamento de base pode ser diferente mas aparência coerente. Não gravar apenas overlay de UI. |
| RF06 | E/H | Captura rápida automática; confirmar apenas quando aquisição terminou; processamento posterior não trava visor; fila limitada com aviso. |
| RF07 | E/H | Retrato com controle intuitivo de intensidade, bordas naturais; manter base sem bokeh se suportado, não inventar profundidade; fallback claro. |
| RF08 | E/H | Noturno com indicação de estabilidade durante aquisição, reduzir ruído sem converter noite em dia; fallback quando movimento inviabilizar fusão. |
| RF09 | X/H | Ultra HD usa resolução realmente exposta ou SR validada; metadados honestos; sem opção falsa de 48/108 MP. |
| RF10 | E/U,H | Zoom contínuo e atalhos úteis; preservar maior detalhe possível; limites reais, indicar digital, sem falsa teleobjetiva. |
| RF11 | E/H | AF por toque quando suportado, exposição por gesto simples, trava AE/AF opcional; frontal foco fixo sem falsa resposta. |
| RF12 | E/H | Flash traseiro auto/on/off conforme hardware, temporizador, grade, proporções e espelhamento de selfie controláveis; sem flash físico frontal fictício. |
| RF13 | E/U | Vídeo: iniciar/parar, duração visível, áudio opcional, arquivo reproduzível e compartilhável, câmera frontal/traseira, estilo selecionável antes de gravar. |
| RF14 | E/U | Gravação incorpora a cor escolhida, ruído reduzido e exposição estável; evitar clipping, flicker, banding, pumping, halos e fantasmas. |
| RF15 | E/U | Estética cinematográfica por cor, gradação, contraste, estabilidade, exposição, opção de cadência quando suportada; não alegar modo Apple Cinematic. |
| RF16 | E/U | Motion Photo: foto estática de alta qualidade + clipe pré/pós-disparo quando habilitado; reprodução por gesto, exportar foto/vídeo, áudio conforme opção. |
| RF17 | E/H | Galeria simples de últimas capturas; indicador de processamento; mídia legível via galeria Android conforme formato. |
| RF18 | E/H,U | Editor não destrutivo: escolher/reaplicar estilo, intensidade, recortar/girar, comparar antes/depois, restaurar original; exportar cópia. |
| RF19 | C/U | IA local opcional no editor para imagem existente: sugerir correção adaptativa de luz, cor, ruído; comparar e rejeitar; conservar conteúdo e original. |
| RF20 | C/H | Assistente discreto, desligável; no máximo uma dica contextual por vez, nunca bloquear captura nem inventar recomendação segura de foco. |
| RF21 | E/H | Operação offline, sem conta; primeira abertura não depende de download de LUT/modelo para recursos essenciais. |
| RF22 | E/U,H | Integração Android por caminhos públicos: salvar, abrir, compartilhar, atalhos permitidos; documentar limites de câmera padrão/tela bloqueada. |
| RF23 | E/H | Gerenciamento automático de armazenamento, RAM, fila e calor; aviso se recurso indisponível; nenhuma foto já confirmada perdida silenciosamente. |
| RF24 | E/H | Atualização de app/HyperOS redetecta capacidades, preserva mídia e estilos; fallback seguro, testes de regressão e restauração. |
| RF25 | E/A | Diagnóstico local opcional, exportação de relatório sem fotos por padrão, nomes humanos com câmera, modo, estilo e etapa; sem IDs técnicos na rotina. |
| RF26 | X/A | Alterar intensidade do estilo em faixa segura (padrão 100%); comprovar significado nos dois motores; não alterar baseline automaticamente. |
| RF27 | X/A | Troca de estilo durante vídeo, câmera durante gravação, pausa/retomada, slow motion e time lapse: avaliar separadamente; não inventar comportamento nem criar opção inoperante. |

## 9. UX/UI — especificação da experiência pretendida

Interface em orientação retrato e paisagem, dark chrome para destacar a cena, contraste acessível, feedback tátil opcional e tipografia legível. A interface deve usar uma estrutura própria inspirada nos melhores aplicativos premium, não reproduzir identidade Apple/Samsung. Evitar estética de dashboard, excesso de menus e páginas de configurações no caminho crítico. O usuário gostou da ideia de seletor giratório, mais simples que PRFL. Wireframe abaixo é proposta de hierarquia, não layout pixel-perfect.

```
┌───────────────────────────┐
│ flash   movimento   ⋯    │  ações contextuais e estado
│                           │
│       VISOR AO VIVO       │  foto/vídeo já com estilo
│     [ foco / exposição ]  │  sem gráficos técnicos por padrão
│                           │
│       1×  2×   …          │  zoom: atalhos validados
│      ◉  ●  ●  ●  ●        │  seletor rotativo quando aberto
│          Natural          │  nome + intensidade opcional
│  NOTURNO RETRATO FOTO VÍDEO│  seletor horizontal de modos
│  última foto  ◎    ↻     │  galeria, obturador, câmera
└───────────────────────────┘
```

- **Visor:** ocupa maior parte da tela, sem deformar proporção; composição respeita recorte de saída; grade opcional; controles sobrepostos com contraste adaptativo. Preview mostra cor/temperatura/contraste do estilo; deve evitar estourar fundo que a foto final controla, na medida em que dados de prévia permitem. Indicar estado de captura noturna ou processamento discretamente. Não simular HDR real com compressão indiscriminada do visor. 
- **Modos:** trilho de modos com texto em português, seleção por toque ou swipe. Foto é modo cotidiano. Vídeo muda botão para vermelho e mostra tempo; Retrato adiciona desfoque; Noturno indica tempo; Ultra HD acessível por opção contextual/modo quando suportado. Motion Photo é alternância no modo Foto, não um modo de vídeo contínuo. A ordenação final será validada em protótipo.
- **Estilos:** ícone acessível em um toque; roda/arco/carrossel com miniaturas da cena usando a transformação, nome claramente visível, seleção com snap e feedback; Natural no centro/padrão inicial, opções ao lado; tocar diretamente ou deslizar, sem recarregar app/XML. Fechar painel volta ao visor mantendo estilo. Alternar câmera ou modo conserva escolha quando suportado e informa quando não; nunca altera estilo de forma silenciosa. Não executar sete inferências pesadas simultaneamente para miniaturas; derivar a partir de preview reduzido, cache limitado. Intensidade em painel secundário, se implementada. 
- **Captura:** resposta tátil/visual imediata sem fingir foto salva; mostrar miniatura quando publicação completa; enquanto processa, indicar pendência de modo não intrusivo. Erro de gravação não deve parecer sucesso. 
- **Configurações:** painel de usuário comum: resolução/FPS suportados, foto em movimento, som/temporizador/grade, espelhamento, salvar original, privacidade/armazenamento, versão/diagnóstico. Não exibir controles Libpatcher, matrizes, ID de hardware, hex, curva gamma por padrão. Configuração avançada de engenharia pode existir exclusivamente em build de diagnóstico. 
- **Galeria/editor:** abrir última foto, navegar, zoom, tocar/pressionar para movimento, editar/compartilhar/excluir com feedback. Botão comparar antes/depois; restauração; estilo reconhecível por nome; não aplicar LUT duas vezes. 
- **Acessibilidade:** descrição de ícones e estado, alvos de toque adequados (referência Android 48 dp), suporte a TalkBack e escala de fonte; não indicar estado só por cor; português; animações não devem atrasar ação. 

## 10. Fluxos e estados conceituais

| Fluxo | Normal | Falha/contrato negativo |
|---|---|---|
| Início | verificar permissão e capacidade → abrir sessão → preview | Se câmera ocupada/revogada, liberar sessão, oferecer tentar novamente; não travar. |
| Foto | toque → adquirir quadros → confirmar fim da aquisição → persistir base recuperável → processar → publicar | Se quadro insuficiente, usar melhor captura válida quando permitido e informar degradação; se não houver base válida, falha explícita. |
| Alternar câmera | encerrar sessão anterior → abrir nova → aplicar perfil por lente | Sem duas sessões concorrentes não comprovadas; não perder jobs já persistidos. |
| Selecionar estilo | selecionar ID → resolver LUT/calibração → atualizar preview → snapshot da receita no disparo | Alteração posterior não modifica jobs já capturados; falha do LUT não vira outro estilo silencioso. |
| Vídeo | preparar stream/codec → gravar → finalizar → validar → publicar | Interrupção/armazenamento cheio: finalizar segmento recuperável, marcar parcial; não publicar corrompido como concluído. |
| Motion | buffer prévio limitado → disparo estático → captar trecho posterior → sincronizar → publicar | Se clipe falhar, salvar foto válida e indicar movimento indisponível; nunca baixar foto à força. |
| Editor | importar/selecionar → aplicar receita não destrutiva → comparar → exportar nova renderização | Cancelar não altera original; falha não corrompe mídia. |
| Atualização | preservar mídia/receitas → detectar versão → validar perfil/combinações → liberar recursos | Se incompatível, desabilitar recurso afetado e indicar; manter SGCam de referência intacta. |

Estados propostos: sessão `INATIVA → ABRINDO → PREVIA → RECONFIGURANDO → PREVIA/ERRO → ENCERRADA`; captura `SOLICITADA → ADQUIRINDO → ADQUIRIDA → BASE_PERSISTIDA → PROCESSANDO → PUBLICANDO → CONCLUIDA`, alternativas `CANCELADA / PARCIAL / FALHOU`; vídeo `PREPARANDO → GRAVANDO → FINALIZANDO → VALIDANDO → CONCLUIDO`, alternativas `PARCIAL / FALHOU`; Motion `BUFFERIZANDO → CAPTURANDO → SINCRONIZANDO → PUBLICANDO`, alternativas foto somente ou falha. Editor `ORIGINAL → RECEITA_EM_EDICAO → EXPORTANDO → COPIA_PUBLICADA`, cancelar volta ao original. Estados definitivos, capacidade de retomar após crash e comportamento exato de gravação em background dependem da Technical Spec; nesta descoberta, não gravar clandestinamente quando sair da tela. Separar confirmação visual de aquisição e confirmação de persistência. A fila não pode ser ilimitada; troca de estilo/câmera não deve invalidar mídia em trânsito.

# Parte III — Qualidade, contratos e experiência de uso

## 11. Requisitos não funcionais e contratos negativos

| ID | Requisito | Aceite/negativo |
|---|---|---|
| RNF01 | Não regressão fotográfica | Comparação cega/pareada com SGCam + 2.1; nenhuma regressão material recorrente; aprovação do operador; não substituir antes do gate. |
| RNF02 | Vídeo superior à câmera original como objetivo | Comparação controlada de cor, ruído, estabilidade, detalhe, som e FPS, em frontal/traseira; não confundir saturação com qualidade. |
| RNF03 | Fidelidade e consistência | Sem deformações, alucinações, remoção de marcas ou dupla aplicação de LUT; resultados previsíveis por estilo. |
| RNF04 | Performance responsiva | Medir latência ponta a ponta, jank, FPS sustentado, memória e energia física; metas candidatas §20. |
| RNF05 | Privacidade offline | Nenhum tráfego necessário em uso essencial; permissão mínima; auditoria de dependências e tráfego. |
| RNF06 | Resiliência | Falhas de câmera, codec, memória, armazenamento e lifecycle não corrompem mídias concluídas; retomada conservadora. |
| RNF07 | Interoperabilidade | JPEG SDR sRGB e vídeo compatível são baseline candidata; testar galeria, compartilhamento e transferência; Motion Photo tem fallback estático. |
| RNF08 | Manutenção | Reprodutibilidade de build, versões fixadas, mudanças rastreáveis, assinatura preservada, perfil por firmware e rollback. |
| RNF09 | Segurança | Nenhum root, código nativo opaco de procedência não verificável, coleta excessiva, chaves no repositório ou alterações no sistema. |
| RNF10 | Usabilidade | Seleção de estilo em no máximo dois gestos a partir do visor como alvo; nome visível, sem configuração técnica obrigatória, ações acessíveis. |
| RNF11 | Economia de recursos | Orçamento de memória/bateria/temperatura com limites e degradação controlada; não assumir que 8+4 GB significa 12 GB físicos. |
| RNF12 | Reprodutibilidade cromática | Arquivos LUT e versão de pipeline identificáveis por hash; padrões de orientação/cor testados. |
| RNF13 | Transparência | Nenhum rótulo de resolução, FPS, HDR, zoom, estabilização ou IA não comprovado. |

**Contratos negativos transversais:** é proibido apresentar imagem ampliada como resolução nativa; aceitar novo disparo para descartá-lo sem aviso; salvar somente miniatura; emitir sucesso antes de persistência; substituir original ao exportar; aplicar efeito apenas no visor e prometer vídeo filtrado; assumir que `.cube` e PNG são equivalentes sem teste; forçar câmera auxiliar não verificada; alterar perfil aprovado automaticamente por atualização; integrar bibliotecas extraídas de APK ou shaders de origem duvidosa sem autorização/licença; enviar fotografias a APIs externas; usar processamento que desabilite sinais de privacidade do Android; expor fotos anteriores em tela bloqueada; transformar desempenho de emulador em benchmark físico; modificar a SGCam instalada ou removê-la no processo de teste.

## 12. O que significa vídeo cinematográfico neste projeto (CASO funcional)

O desejo é qualidade e estética de vídeos produzidos com celulares premium, inclusive inspiração nas campanhas cinematográficas da Apple. Traduzir em atributos técnicos e observáveis, não em promessa de cinema profissional em qualquer condição: exposição contínua com realces protegidos; cor controlada e profunda; tom de pele natural; transições AE/AWB estáveis; balanço entre detalhe e ruído; movimento suave; estabilização eletrônica quando realmente suportada; áudio inteligível e sincronizado; formato reproduzível; estilos quentes, frios, monocromáticos e outros iguais em identidade aos de fotografia. Controlar reflexos/flare dentro dos limites ópticos; não fabricar iluminação ou apagar defeitos reais. Um take cinematográfico também depende de luz, enquadramento, movimento do operador, ambiente e sensor.

Modo padrão candidato: SDR 1080p30, ambos os sensores se disponível; 1080p60 traseira opcional somente quando demonstrada; não presumir frontal 60. 24 FPS/25 FPS candidatos para estética, sujeitos a intervalos suportados, antiflicker e codec; no Brasil rede elétrica 60 Hz pode influenciar iluminação, testar de fato, não forçar regra de obturador de 180 graus em baixa luz. Nenhum modo 4K, HDR10/Dolby Vision, Log verdadeiro, ProRes ou estabilização óptica inventados. Caso exista captura de profundidade/segmentação de vídeo, efeito de foco cinematográfico deve ser investigado como capacidade separada, não obrigatório à definição de estética cinematográfica; tracking, consistência temporal e recorte de cabelo têm custo próprio. O usuário deve escolher se deseja isso para a primeira release depois da demonstração básica.

# Parte IV — Dossiê de engenharia e investigação a executar

## 13. Panorama de alternativas e evidência pública atual

**Nível da pesquisa desta revisão:** consulta a documentação/repositórios/changelogs públicos, inspeção direta do XML e artefatos locais; não houve clonagem, auditoria integral linha a linha de Photon Camera, compilação nem benchmark no Redmi. Páginas de fonte do tag tentadas nesta sessão não foram recuperadas; logo nenhuma classe/método interno, dependência transitive ou comportamento real deve ser considerado confirmado. A próxima descoberta deve fazer a auditoria reproduzível no commit fixado. Não confundir os dois projetos PhotonCamera.

### 13.1 Photon Camera de bjzhou — primeiro candidato, não escolha aprovada

Repositório `https://github.com/bjzhou/PhotonCamera` [S02], página de releases [S03]. README declara Android 11+ (minSdk 30), Camera2 e Jetpack Compose; código do projeto Apache 2.0 **com exceções** para terceiros, modelos, fontes, LUTs e outros assets. Tag exibido como v1.29.1, commit abreviado ce0581b, listado em 26 de novembro; consultar SHA completo, data e assets oficiais antes de congelar. A tag é referência de investigação, não obrigação de adotar a release mais recente.

| Capacidade | Evidência declarada | Condição para Aura |
|---|---|---|
| LUT PNG/CUBE/XMP, preview shader | README | Teste do atlas 64³ Aura, interpolação, orientação, cor e ordem do pipeline. |
| Receitas de cor | README | Isolar base técnica dos estilos; desativar look upstream que duplicaria Aura. |
| Motion Photo multivendor | README | Validar clipe e foto no Redmi/HyperOS, compatibilidade galeria e efeito no clipe. |
| Burst, fusão, SR e redução de ruído | README | Comparar com HDR+ de SGCam; não assumir mesma implementação, qualidade ou latência. |
| Bokeh | README em inglês menciona MiDaS v2 local otimizado para Qualcomm; outras versões/idiomas podem divergir | Auditar modelo exato, backend e licença; Helio G99 é MediaTek, não Snapdragon. |
| Phantom Mode | README descreve captura via câmera do sistema com LUT do Photon | Investigar se usa intent/integração OEM, entrada realmente disponível, resolução, retorno, UX e isolamento; não equivale a chamar SGCam. |
| Vídeo e LUTs | Releases mencionam tratamento de cor em vídeo Log/LUT, escolha entre monitoramento e saída convertida, opção App Processing | Validar que efeito é codificado no arquivo e não apenas monitor, formato, resolução/FPS e qualidade de vídeo SDR. |
| IA local | Releases v1.28.6 relatam modelos locais de color matching e denoise no editor | Auditar pesos, backends, custo real e dependências; opcional. |
| IA online | README menciona Google Nano Banana 2 para análise de referência e geração de LUT | Não é evidência de inferência local; não incorporar serviço de rede ao núcleo offline. |
| UI | README declara Compose, releases relatam melhorias no painel de filtros | Base candidata, não aceitar UI upstream complexa como UX final. |

Os changelogs também relatam correções de ruído em áreas escuras, falhas de IA, bokeh, EIS+ e multi-frame em paisagem. Isso reforça a necessidade de regressão por dispositivo. Não copiar módulos `research/` ou assets só porque estão visíveis no GitHub: inventariar procedência, licenças e condições de cada trecho. Se houver código derivado de binários de terceiros sem licença clara, isolar/rejeitar. O app pode conter dependências, rede, analytics, download de modelos ou interfaces específicas; nenhuma foi aprovada nesta fase. Não usar issue sem confirmar conteúdo e commit; os dois projetos são independentes, inclusive com discussão pública sobre colisão de nome [S04].

### 13.2 SGCam 8.5.300 V24 de Shamim — referência fotográfica e possível integração

Distribuição pública de APK modificado da Google Camera [S05]; changelog histórico registra LUT e bibliotecas por perfil, suporte CUBE e ajustes do processamento [S06–S08]. A própria interface no Redmi expõe Módulo adicional → lente → Configurações de perfil → perfil → Pós-processamento → seleção LUT/intensidade. O XML real confirma os vínculos. O motor HDR+, Libpatcher e estruturas internas não possuem SDK público verificável para extração e incorporação em nosso aplicativo; código proprietário não é automaticamente reutilizável por uso pessoal. Não confundir SDK público Camera2 com motor GCam. Não assumir licença que permita modificar/redistribuir APK ou biblioteca `.so`.

**Rotas permitidas para investigação:** (A) preservar SGCam instalada como referência independente; (B) verificar intents/contratos públicos oficialmente documentados ou fornecidos pelo mantenedor; (C) solicitar autorização/licença para integração oficial se existir; (D) usar conhecimento publicamente documentado de HDR+ como referência científica e implementação aberta autorizada. Se o único caminho exigir assinatura Google, alteração de pacote, hook interno, engenharia reversa incompatível com licença, root ou copiar binário proprietário, rejeitar essa rota. Um launcher que abre SGCam é uma conveniência, não cumpre o produto unificado, pois não controla preview/estilos/captura internamente. Não prometer comunicação interprocesso arbitrária. Nunca substituir a instalação que funciona por uma APK experimental.

**Vídeo SGCam:** o operador verificou visualmente que os estilos fotográficos não apareceram e o vídeo ficou ruidoso/superexposto. O mapa atual registra 1920×1080 a 60 FPS; testar o app com 30 FPS em cenário controlado, sem tocar nas chaves de fotografia e usando cópia separada do preset. Menor tempo de exposição disponível a 60 FPS pode contribuir para ruído, mas não explica por si só o defeito. A cadeia de captura fotográfica multi-frame não é a mesma do stream de vídeo. O objetivo não é forçar LUT fotográfico pela via de vídeo da SGCam sem evidência.

### 13.3 Outras alternativas e regra de decisão

| Caminho | Benefício | Risco/ônus | Prioridade de investigação |
|---|---|---|---|
| SGCam + Aura 2.1 como app separado | Qualidade comprovada na preferência do usuário | Vídeo, preview e UX insuficientes | Fallback obrigatório, nunca descartar. |
| Fork seletivo do Photon de bjzhou | Camera2, Compose, LUT, motion, vídeo e edição declarados | Pode haver regressão de foto, device-specific, licenças de terceiros, desempenho | Primeiro candidato. |
| Componentes autorizados do Photon + captura alternativa pública | Evita dependência monolítica; reaproveita UI/render | Custo de integração, diferença de entrada | Investigar se fork não atingir foto. |
| PhotonCamera de eszdman [S09] | Outro projeto aberto de fotografia computacional | GPL-3.0-or-later declarada; avaliar obrigações se combinar/distribuir | Comparador algorítmico, não confundir com bjzhou. |
| Camera2/CameraX + pipeline reduzido | APIs oficiais, controle próprio | Qualidade anterior do Aura insuficiente; esforço de calibração | Fallback de pesquisa, não iniciar de novo por padrão. |
| Camera OEM pública/extensão/Phantom | Pode aproveitar ISP OEM | API e qualidade não garantidas; estética nativa já foi rejeitada em fotos | Teste comparativo. |
| Open Camera/alternativas maduras | Referência de captura manual e vídeo | Não garantem processamento ou UX desejados; licenças a auditar | Comparação auxiliar apenas se necessário. |

**Decisão estruturante bloqueada:** não há motor aprovado. Não escolher framework porque é popular. Se uma base aberta atingir a qualidade alvo, preferir reaproveitamento seletivo legal, com superfície de manutenção reduzida. Caso uma solução híbrida não consiga integrar fotografia de qualidade dentro de um processo único, manter SGCam e não declarar a migração concluída. O operador prefere estagnação à regressão.

## 14. Protocolo de pesquisa aprofundada (R01–R10)

Cada pesquisa deve produzir conclusão, fontes, versão/commit, evidência reproduzível, riscos, decisão e critérios de rejeição. R01–R05 podem ser auditadas em paralelo sem implementação de produto; R06+ dependem de candidatos que passaram licenças e arquitetura mínima. Nenhum experimento autorizado automaticamente: elaborar spec de spike, aprovação e handoff limitados antes de CODE.

| ID | Questão a fechar | Evidência exigida |
|---|---|---|
| R01 | Congelar referência SGCam | Nome/versão/pacote exato instalado, variant/assinatura/hash se obtível sem root; cópia dos XML/LUT, lista real de modos e perfis; não enviar APK proprietário. |
| R02 | Auditoria Photon bjzhou | Commit SHA/tag, árvore real, build.gradle/settings/manifest, módulos e dependências, caminho de dados Camera2→preview→foto→vídeo→editor, shaders, uso de rede, modelos e licenças; apontar arquivos/linhas, não presumir nomes. |
| R03 | Proveniência/licenças | LICENSE, NOTICE, SBOM e lista de assets/weights/fonts/shaders; permissões, obrigações, trechos proibidos; revisão do material SGCam, TrueShot e LUTs. |
| R04 | Integração SGCam | Confirmar existência/ausência de API ou contrato oficial suportado; listar alternativas legais; evitar extrair engine fechada. |
| R05 | Comparar candidatos | Matriz com requisitos RF, funcionalidades verificadas em fonte, custo, dependências, compatibilidade, evidência negativa, alternativas. |
| R06 | Build upstream intacto | Build reproduzível, APK separado e auditado, instalação física sem alterar referência; permissões e tráfego; testes de fumaça, sem customização de UI. |
| R07 | Compatibilidade Aura LUT | Importar sete LUTs exatos, validar interpretação de cor, comparar mesma imagem entre renderers, versões SDR/HDR, verificar preview/foto/vídeo e dupla aplicação. |
| R08 | Benchmark qualidade fotográfica | Matriz controlada §19, SGCam + 2.1 como controle, nativa e Photon; comparação cega e aprovação operador. |
| R09 | Benchmark vídeo e motion | Nativa vs SGCam vs Photon, perfis selecionados, arquivo codificado, ruído temporal, FPS, áudio, estabilidade, motion e custo térmico; medir, não prometer. |
| R10 | Decisão de adoção e escopo | Revisar gates, PPD, arquitetura, V1 parcial/completa, riscos e stop conditions. Se não atingir baseline, iterar com hipóteses limitadas ou interromper. |

Auditoria de código (R02): mapear subsistemas com dependências e ownership; localizar pontos reais de seleção de câmera, requests, sessão, aquisição RAW/YUV/JPEG, alinhamento/merge, processamento SDR/HDR, importação e sampling LUT, preview/encoder, estabilização/NR, buffer Motion Photo, metadados XMP, galeria, IA e storage. Para cada componente marcar: reutilizar sem mudança, adaptar, substituir, excluir ou bloquear; justificar. Verificar suporte a Qualcomm-only, dependências proprietárias, código nativo/ABI, requisitos GPU, modelos grandes, chamadas a rede, analytics, permissões e serviços. Inspecionar caminhos de erro, lifecycle, fila, memória e teste. Não portar o app inteiro se muitos componentes não servem ao propósito; não retirar componente crítico sem teste de não regressão. Repetir a auditoria se atualizar upstream. O repositório de referência é público; não há necessidade de acesso ao GitHub privado do operador para esta pesquisa, mas antes de retomar código Aura anterior recuperar PR/branch de forma explícita.

## 15. Arquitetura conceitual candidata e fronteiras

A arquitetura seguinte é um modelo de responsabilidades independente de stack, para orientar auditoria e evitar acoplamento entre UX e captura. Não implica reimplementar todos os módulos se Photon já os fornece. Nenhum nome de classe/arquivo é uma decisão de implementação. A Technical Spec deverá registrar contratos, versão de API, erros, dependências e responsabilidade concreta somente após R01–R10.

```
 Interface Aura / galeria / editor / seletor circular
                    |
       Orquestrador de modos e capacidades
                    |
       Captura e sessão por rota/câmera/firmware
          /              |                \
   Foto estática     Preview / vídeo       Motion buffer
     |                    |                     |
   ISP/fusão         ISP + NR/AE/AWB      sincronização
     |                    |                     |
   Render base      Render base temporal  render consistente
          \               |                 /
             Aura Color — catálogo versionado
                    |
         publicação / codec / mídia / receita
                    |
              Editor opcional local
```

**Módulos funcionais candidatos:** (1) Camera Capability Registry, (2) Capture Orchestrator, (3) Photo Processing Adapter, (4) Preview Renderer, (5) Video Renderer/Recorder, (6) Color Style Registry, (7) Motion Coordinator, (8) Media Repository e galeria, (9) Non-destructive Editor, (10) Resource Governor, (11) Optional Intelligence Adapter, (12) Diagnostics & Benchmark. Preferir adaptar os equivalentes upstream onde existentes, em vez de adicionar camadas vazias. A fronteira do motor fotográfico deve aceitar imagem base e metadados verificáveis e devolver resultado/estado de qualidade; nunca prometer acesso à saída da SGCam quando a API não existe. A fronteira cromática recebe espaço de cor, faixa, perfil/versão, intensidade e parâmetros de renderização, e entrega transformação de cor sem alterar geometria. O preview não pode ser uma segunda aplicação do mesmo estilo ao arquivo. A fronteira de vídeo deve controlar timestamps e encoder, preservando áudio. A fronteira de mídia separa original, cópia renderizada, receita e temporários.

Stack candidata: reaproveitar Kotlin/Compose e Camera2 do Photon se confirmados no commit, considerar CameraX CameraEffect/SurfaceProcessor como alternativa de vídeo [S10], Android MediaCodec/MediaMuxer se necessário e APIs de mídia públicas. Não combinar dois pipelines de sessão sem teste de coexistência. Render GPU por shader (OpenGL ES ou tecnologia efetivamente compatível com o código upstream; medir Mali); CPU como fallback só se cumprir desempenho. Não fixar Room, DI framework, NDK, LiteRT, OpenCV, Halide, MediaPipe, etc. sem evidência de necessidade e licença. Não impor refactor total: priorizar caminho de dados que já funciona.

## 16. Engenharia de imagem: fotografia, estilos e preview

- Foto: distinguir exposição/foco/medição, aquisição RAW ou ISP-processed, HDR de captura, renderização e exibição. Preferir o melhor caminho empiricamente, não RAW por ideologia. RAW permite controle mas exige calibração/demosaic, black/white levels e perfil de cor corretos. A rota YUV/JPEG recebe ISP já processado; não fazer dupla correção. Fusão multi-frame exige alinhamento, rejeição de quadros ruins, controle de movimento, calibração e tempo. HDR+ de pesquisa [S14–S15] é referência científica, não código da SGCam disponível. Se usar bracketing, testar ghosting, realces e custo. Não inferir resolução comercial nem reconstruir detalhes não captados.
- Cor: primeiro estabelecer render base tecnicamente coerente para cada lente, iluminante e modo; depois aplicar exatamente o estilo. Verificar espaço de entrada/saída (sRGB/linear/gamut amplo, matriz YUV, faixa full/limited), orientação e nível de interpolação. Não aplicar LUT SDR diretamente em log/PQ/HLG sem transformação adequada. Verificar leitura de atlas e canais com rampas, patches primários e cinzas, teste de identidade e monocromático. Evitar desaturação de pele arbitrária, conversão com clipping e amplificação de ruído cromático; manter intenção forte dos estilos artísticos. LUT não reduz ruído nem aumenta resolução. Render final e preview compartilham versão e semântica de cor, não precisam compartilhar resolução ou fusão. 
- Tom e exposição: reduzir aspecto lavado sem escurecer indevidamente pele e sombras; controlar realces com curva suave; preservar sombras com informação. Avaliar balanço de branco sob luz quente, fria e mista; não confundir balanço de branco de aquisição com transformação criativa do estilo. Em RAW, tratar ruído antes de operações que amplificam; em YUV/JPEG, evitar denoise agressivo e halos. Nitidez deve acentuar contorno real, não poros, ruído ou textura inventada. 
- Preview: preservar fluidez e qualidade percebida. Reaproveitar SurfaceTexture/renderer upstream quando comprovado; aplicar LUT em GPU com textura compartilhada, transformações de cor corretas, escalonamento eficiente. Estimar exposição e realces a partir da prévia; a fusão final pode recuperar informação indisponível no stream, então não prometer WYSIWYG exato. Reduzir ruído da prévia sem atrasar resposta. Tratar cor do display e brilho separadamente da qualidade da captura. Não capturar screenshot da prévia como foto de produção. Avaliar diferença de tom/temperatura e correspondência de composição, incluindo recorte e espelhamento.
- Retrato: modelo de profundidade/segmentação somente quando suportado e aprovado; bordas, oclusões, cabelo, transparência e falha de confiança. Preservar original sem desfoque para edição quando possível. Noturno: adaptativo a movimento/ISO/tempo; não obrigar usuário a segurar aparelho enquanto só processa. Ultra HD/zoom: usar melhor resolução acessível, avaliar SR baseado em dados reais e não apenas upscale; informar natureza computacional. Sem OIS não prometer estabilidade física.

## 17. Engenharia de vídeo e fotografias em movimento

### 17.1 Vídeo

Cadeia candidata: Camera2/ISP entrega stream → gestão de exposição/AWB e controle de ruído disponíveis → conversão para domínio de render adequado → denoise/ajustes temporais se necessários → LUT/curva → preview e superfície de encoder com a mesma transformação → multiplexação de vídeo e áudio → mídia. Reutilizar pipeline upstream antes de desenvolver outro. CameraX CameraEffect expõe alvos PREVIEW e VIDEO_CAPTURE [S10], o que permite investigar alternativa, mas não garante suporte do Redmi nem qualidade. Evitar cópias GPU→CPU por quadro; usar surfaces e buffers reutilizados se compatível. O tamanho do render, resolução e bitrate precisam refletir a capacidade real. Codec de baseline candidato AVC/H.264 em MP4 + AAC quando áudio disponível; HEVC opcional sujeito a interoperabilidade; HDR/log só após validação de captura, metadados e exibição. A cor SDR deve estar marcada corretamente (matriz, primárias, faixa, transfer function) no arquivo.

Para NR: primeiro medir nativa e Photon sem mudanças, investigar Camera2 NOISE_REDUCTION_MODE suportado, diferença da rota ISP, ganho e exposição, 30 vs 60 FPS. Se necessário, testar filtro espacial leve edge-aware e temporal motion-aware com rejeição em movimento/cortes; preservar textura e evitar smear/trails. A mesma LUT pode amplificar ruído; avaliar antes e depois. Não transportar algoritmo de fusão HDR+ de foto quadro a quadro para vídeo sem mensuração. Medir FPS real, frame drops, timestamps monotônicos, A/V drift, latência, resolução, bitrate, energia, estabilidade térmica e capacidade de gravação prolongada. Ajustes automáticos com suavização temporal para evitar flicker/pumping. Mudança de estilo durante gravação não faz parte do contrato fechado: congelar receita por take como proposta conservadora até validar troca contínua. Não permitir ganho de contraste à custa de clipping ou vídeo escuro/ruidoso. Em calor elevado, preferir avisar, reduzir qualidade de preview ou concluir gravação com segurança, nunca trocar FPS/resolução silenciosamente em um arquivo.

### 17.2 Motion Photo

Foto com movimento é uma fotografia principal real + trecho de vídeo do mesmo momento (não vídeo separado disparado depois nem GIF inventado). Especificação Android Motion Photo 1.0 [S11] usa metadados XMP e vídeo associado ao arquivo de imagem; verificar compatibilidade do formato JPEG escolhido, offsets, timestamps e apresentação na galeria HyperOS/Google Photos. Não alegar interoperabilidade com Live Photo Apple sem ensaio. Hipótese de experiência: cerca de 1,5 s antes + 1,5 s depois, duração ajustável apenas se necessário; áudio opt-in; reprodução por pressionar e exportação separada do clipe/foto. Usar buffer circular limitado preferencialmente codificado, não guardar todos os frames RAW; registrar relógio da imagem estática e apresentação do vídeo. Frame-chave anterior ao início solicitado pode exigir ajuste de duração; validar. Aplicar o mesmo estilo ao clipe e à foto; diferença residual de tone mapping aceitável somente após teste. Testar `preview + image + video` em cada lente, impacto no HDR, movimento, memória e calor. Se Motion Photo reduzir a qualidade foto-only abaixo da referência, desabilitar motion para a combinação afetada ou não liberar o recurso, de forma explícita. Nunca sacrificar a qualidade estática apenas para obter o clipe. Se vídeo falhar, foto válida deve permanecer; se foto falhar, não mascarar com frame do vídeo.

## 18. Inteligência local, desempenho, armazenamento e segurança

**IA deixa de ser requisito da captura.** Priorizar algoritmos determinísticos com adaptação baseada em histogramas, iluminação e estatísticas locais; não chamar isso de modelo neural. Candidato posterior: modelos leves para recomendar curvas/LUTs ou grade bilateral (HDRNet/Deep Bilateral Learning [S16]), máscaras e denoise conservador. Preferir avaliar recursos existentes no Photon depois de licenças. O README menciona recurso remoto de geração de LUT e as releases modelos locais no editor: são diferentes. Separar feature opcional e bloquear internet no núcleo; se um dia autorizar remoto, exigir opt-in por imagem, transparência de dados/custo, fallback e nova gestão de mudança. Não presumir NPU/Qualcomm em MediaTek. Modelo e pesos versionados, teste CPU/GPU/delegate, quantização somente se qualidade mantida. Não treinar com imagens pessoais sem autorização específica; não usar uma selfie como dataset. Não reconstruir rostos nem remover marcas. Antes/depois e restaurar original obrigatórios no editor com IA. Se consumo for excessivo ou não houver ganho, não integrar.

**Memória e GPU:** 12 MP RAW × 2 bytes = 24 MB de dados por quadro, sem overhead; 8 quadros = 192 MB; RGB float32 × 3 = 144 MB por imagem. Frontal 5,04 MP RAW ≈10 MB. 1080p YUV420 ≈3,11 MB por quadro, RGBA8 ≈8,29 MB; 90 quadros YUV (~3s30) ≈280 MB brutos, sem overhead; ring buffer codificado é preferível se não comprometer foto. São estimativas de payload, não PSS. Considerar buffers HAL/GPU, strides, pools, codec, JNI, intermediários, cópias e processos do sistema. Limitar concorrência, liberar ImageReader, fechar recursos, evitar fila sem limite, processar por blocos quando pertinente. Não contar RAM expandida como física. Medir consumo de app e global; nenhum número nominal basta para aprovar desempenho. Governador deve reduzir preview/efeitos opcionais sob pressão e preservar persistência. Testar perda de sessão, morte do processo e retorno foreground.

**Armazenamento:** fotos e vídeos publicados em mídia acessível ao usuário, originais preservados conforme política a validar; receitas pequenas associadas por ID/hash, versão de LUT e parâmetros; original ou base necessária ao editor nunca exclusivamente em cache. Arquivos temporários em storage privado; verificar espaço antes de aceitar job, reserva e limpeza controladas; publicação atômica ou via MediaStore IS_PENDING quando pertinente; validar arquivo antes de torná-lo visível. Não apagar original sem ação explícita. Evitar duplicação permanente sem necessidade, especialmente RAW e clipes; não descartar dados necessários a edição não destrutiva. Exportação em arquivo novo por padrão; incluir formato e orientação corretos. Se usuário mover/deletar mídia via sistema, detectar referência perdida e não travar. Backup/restauração de perfis e preferências; migrações versionadas; preservar assinatura de atualização. Não colocar chaves no GitHub; package ID próprio e instalação coexistente com SGCam.

**Integração Android:** usar Camera2/CameraX, MediaStore, Photo Picker/SAF, compartilhamento e shortcuts oficiais quando aplicáveis. A partir de Android 11, resolução de certos intents implícitos de captura é restrita a câmeras pré-instaladas do sistema [S12]; um aplicativo pode implementar sua própria câmera internamente, como WhatsApp, sem delegar. Não existe garantia de substituir essa interface ou o atalho da tela de bloqueio do HyperOS. Testar somente caminhos permitidos (ícone, atalhos, galeria/compartilhar, widgets ou launchers se compatíveis), respeitar keyguard e permissões. Não usar overlay, acessibilidade ou root para interceptar câmera de outro app. Não expor fotos anteriores em tela bloqueada. Atualizações HyperOS podem alterar HAL, stream combinations, cam IDs e extensões: reconsultar e perfis versionados, realizar smoke test, permitir retorno ao último perfil seguro e manter referência independente.

**Segurança e manutenção:** build reprodutível, commits fixados, inventário SBOM, dependências/weights/assets licenciados, permissões mínimas e ausência de segredos. APK experimental próprio assinado, SHA-256 e instruções de instalação; não desativar Play Protect. Auditar upstream para rede e analytics, modelos baixados remotamente, webviews, native libs, código gerado ou extraído, dependências abandonadas. Logs locais sem imagens, GPS, IMEI, serial, identidade, tokens ou conteúdo de fotos. Importação de LUT: verificar extensão, assinatura/formato, dimensões/tamanho, finitude de números, domínio, limites de processamento, path traversal, arquivos maliciosos e fallback seguro. Nunca instalar atualização que force migração irreversível da mídia. Não usar código sem licença só porque está no GitHub.

# Parte V — Protocolo de validação e aceitação

## 19. Qualidade: desenho experimental que protege a baseline

**Gates independentes:** G-FOTO (SGCam + Aura 2.1), G-VIDEO (nativa como mínimo de comparação), G-PREVIEW (representatividade e responsividade), G-MOTION (integridade + não regressão estática), G-UX (simplicidade), G-OPS (recursos, privacidade, manutenção). Não compensar falha em G-FOTO com sucesso em vídeo/UI. Não usar média geral para ocultar regressão em retrato ou frontal. Não aprovar candidato por uma única foto agradável. Cada comparação registra cenário, dispositivo/firmware, app/versão, câmera, estilo, modo, resolução/codec reais, data, iluminação, estado térmico, parâmetros observados, arquivos/hashes e falhas.

**Referências:** B0 = câmera nativa do Redmi em modo comparável, B1 = SGCam + XML Aura 2.1 + LUTs exatos, B2 = Photon upstream sem alteração, B3 = Photon + mesmos LUTs, B4 = candidato refinado. Comparar B0/B1/B2 antes de mudar B2; B3 identifica ganho de estilo e diferenças de pipeline; B4 só altera uma hipótese relevante de cada vez. Imagens do iPhone são referência estética secundária, não controle pareado. Os arquivos reais da baseline e amostras de retrato foram preservados; não utilizar screenshots como métrica de resolução real. Se for útil incluir iPhone no ensaio, mesmo sujeito, iluminação, posição, foco, proporção e configuração comparável, sem alegação universal de superioridade.

### 19.1 Cenários de captura

| ID | Cena | Critérios principais | Modos mínimos |
|---|---|---|---|
| C01 | Luz natural indireta, objeto com cores variadas (cubo/brinquedos) | Matiz, saturação, textura, brancos e pretos, leitura de letras | Foto Natural/Vívido, vídeo |
| C02 | Sol forte e sombra na mesma imagem | Clipping, exposição, detalhe e separação tonal | Foto, vídeo |
| C03 | Interior com luz quente | AWB, tons de pele, madeira e neutros | Foto todos estilos, vídeo Natural/quente |
| C04 | Interior frio/misto | Dominante cromática, realces, gradação | Foto Natural/frio, vídeo |
| C05 | Baixa luz, superfície plana e textura fina | Ruído luma/croma, detalhe real e estabilidade | Foto/Noturno, vídeo 30 FPS |
| C06 | Rosto com luz frontal e contraluz | Naturalidade, reflexos reais, textura, legibilidade de sombras | Frontal/traseira, Foto/Retrato |
| C07 | Movimento do sujeito e câmera | Ghosting, blur, latência, tracking e frames perdidos | Foto, vídeo, motion |
| C08 | Letras, madeira, tecido, vidro, metal | Textura, halos, linhas e reflexos | Foto/Ultra HD/zoom |
| C09 | Lâmpada/janela e fundo escuro, monitor TV | Realces, ruído, flicker/banding | Foto e vídeo |
| C10 | Retrato com cabelo, bordas e fundo detalhado | Segmentação, desfoque progressivo e fidelidade de borda | Retrato |
| C11 | Sequência rápida, armazenamento baixo e interrupção | Recuperação, fila, integridade, calor | Foto/vídeo/motion |
| C12 | Firmware atualizado / permissões revogadas | Regressão, recuperação, UX | Todos afetados |

O teste do operador deve ser curto e guiado: inicialmente 3–5 cenas de alto valor, frontal/traseira, três apps, três repetições quando viável; depois completar matriz por risco em fases. Não pedir 226 fotos para comparar manualmente. Use apoio físico, iluminação estável, enquadramento e distância iguais, sem mudar modo/zoom/FPS/aspecto entre apps sem registro. Para movimento, repetir roteiro padronizado. Comparação de arquivo original (sem recompressão de mensageiro) em mesmo display/brightness, mesmo gerenciamento de cor, mesma escala e crop equivalente. Aleatorizar nomes A/B/C e não exibir origem ao avaliador durante votação; apresentação lado a lado e crops 100% quando resolução comparável. Não incluir apenas cenas que favoreçam candidato; reserve holdout não usado para calibração. Se a câmera estática mudar o sujeito ou a iluminação, registrar limitação; não afirmar diferenças causadas só pelo software. Fotos de pessoas somente autorizadas, sem avaliação de atratividade e sem identificação biométrica.

### 19.2 Métricas e interpretação

- Fidelidade: inspeção de bordas, letras, formas, marcas e textura; pixel alignment quando possível; sem inventar detalhes. Ganho de sharpness aparente não prova resolução. MTF/SFR com carta adequada se disponível; em ausência de carta, registrar nitidez aparente, não MTF certificada.
- Cor: usar carta conhecida e iluminante controlado se possível; ΔE00 para neutralidade Natural e equivalência de render em patches; não aplicar a métrica de fidelidade absoluta cegamente a estilos artísticos. Medir curva tonal, clipping por canal, saturação e desvio de neutros; não tratar branco da parede como referência certificada. Comparar estilo em mesma entrada para verificar equivalência de LUT, separadamente de captura inteira.
- Ruído: analisar ROIs uniformes e variação espacial/temporal, separar luma/croma, ISO/tempo de exposição e tratamento. Textura persistente em posição fixa pode ser detalhe real; ruído pode variar entre frames; comparar com ROI plana e repetições. Não suavizar marcas reais para reduzir métrica. SNR só com procedimento adequado. Em vídeo, investigar flicker, ghosting, temporal variance, blocking e smear; avaliar cortes e movimento rápido.
- Qualidade percebida: nota do operador 1–5 por cor, exposição, detalhe, ruído, naturalidade, estilo e preferência global; empate permitido; registrar preferência e justificativa; cegamento para reduzir viés. Avaliar Natural separadamente de estilo criativo. Um perfil pode ser mais dramático sem ser tecnicamente pior se intenção aprovada e detalhe preservado.
- Métricas computacionais: tempo de abertura, toque→feedback, toque→fim aquisição, toque→publicação, P50/P95 com N declarado, FPS real, frames descartados, timestamps, A/V sync, PSS e pico de memória, temperatura/status térmico, consumo relativo por sessão, tamanho dos arquivos e taxa de erros. Registrar instrumento, unidades, firmware, ambiente e condições. Não transformar uma amostra em P95 confiável; aumentar N de forma proporcional.

## 20. Metas candidatas e limiares de promoção

Os números abaixo são **propostas iniciais do arquiteto para experimentos**, não compromissos confirmados do hardware ou decisões PPD fechadas. Ajuste somente por dados e aprovação do operador. Não aplicar metas inviáveis como motivo para reduzir qualidade visual sem consentimento.

| Gate | Proposta inicial de aceite |
|---|---|
| G-FOTO | Zero falha grave de fidelidade, nenhuma regressão recorrente por cenário crítico (frontal, retrato, contraluz, interior, baixa luz); operador prefere ou considera equivalente ao SGCam na maioria das comparações cegas, sem perda material nos demais. Meta sugerida ≥90% de avaliações empate/melhor, condicionada ao desenho/N e à aprovação explícita. Não concluir por percentual sozinho. |
| G-VIDEO | 1080p30 validado onde suportado; vídeo reproduzível e filtrado, cor e ruído percebidos melhores que câmera nativa no conjunto aprovado, sem regressão material em áudio, estabilidade, exposição e movimento; comparar 60 FPS separadamente. Meta sugerida FPS sustentado ≥29, descartes <1% em condições normais, A/V drift <80 ms em teste de 5 min (validar método). |
| G-PREVIEW | Alvo 30 FPS em luz normal; P95 de troca visual de estilo ≤150 ms e feedback de disparo ≤100 ms; medição controlada da correspondência tonal/cromática, sem exigir igualdade de HDR multiquadro. Queda temporária de FPS no escuro deve ser clara e não falsificar resultado. |
| G-CAPTURE | Foto comum: meta investigativa aquisição ≤500 ms quando viável e render 1–3 s, complexo 3–8 s, excepcional ≤15 s. Latência do Lab mostrou limites reais; usar melhores valores medidos antes de congelar. O operador aceita processamento posterior adicional por melhoria visível, mas deseja poder mover aparelho após aquisição. |
| G-MOTION | Clipe e foto do mesmo momento, duração inicial ~3s com timestamps corretos, estilo coerente, foto estática não inferior ao modo correspondente; galeria compatível ou fallback foto/vídeo claramente exportáveis. |
| G-UX | Abrir, alternar câmera, escolher estilo, tirar foto/gravar, revisar e compartilhar sem conhecimento técnico. Seleção de estilo em 1–2 gestos; teste de tarefas reais do operador, zero requisito de importar XML para uso diário. |
| G-OPS | Sessão de vídeo contínua de 10 min e sequência mista de 20 capturas como alvos de stress iniciais: sem crash/ANR, sem mídia confirmada perdida, sem sobreaquecimento inseguro; registrar temperatura/status térmico, PSS, espaço e bateria. Estabelecer limites após benchmark, não reservar toda RAM. |
| G-OFFLINE | Todas as ações essenciais funcionam em modo avião após instalação, sem tráfego obrigatório e sem dependência de download inicial; permissão de rede auditada. |

**Stop conditions absolutas:** perda material de qualidade fotográfica; erro de integridade persistente; alterações reais de conteúdo; requisito de root/bypass; dependência sem licença clara; envio de imagem não autorizado; vazamento de mídia; calor/instabilidade incompatível com uso seguro; crash recorrente; impossibilidade de validar backend crítico. Interromper a rota afetada, manter referência, registrar evidência negativa. Não insistir indefinidamente em um fork só por investimento já feito. Uma melhoria opcional que não agrega ganho mensurável deve ser retirada, não mantida por vaidade tecnológica.

## 21. Matriz de testes, rastreabilidade e conformidade futura

| Teste | Requisito/decisão | Evidência/aceite |
|---|---|---|
| T01 | RF01, RF06, RNF01 / D01 | Comparação C01–C10, B1 vs candidato, cega; mídia original e relatório. |
| T02 | RF03–05, RF26 / D04,D05 | Sete LUTs hash idêntico; rampas e patches; preview/foto/vídeo; não acumular efeito. |
| T03 | RF02, RF10, RF11, RF12 / D02,D07 | Lentes descobertas, AF real traseiro/fixo frontal, flash/zoom honestos, troca segura. |
| T04 | RF07–09 / D06,D07 | Retrato, noturno, SR quando suportado; rejeitar ghosting/artefato/upsampling enganoso. |
| T05 | RF13–15, RNF02 / D03 | B0 vs SGCam vs candidato em 30/60 quando disponível; medições de ruído, exposição, cor e FPS, vídeo final. |
| T06 | RF16 / D08 | Motion em cada lente/estilo; sincronização, reprodução, exportação, falha clipe→foto preservada. |
| T07 | RF04, RF17, RF18, RNF10 / D05,D09 | Tarefas UI sem menus técnicos, seleção circular, edição reversível, compartilhar. |
| T08 | RF19, RNF03/05 / D10 | IA opcional em modo avião, mesma entrada, antes/depois, licença e custo, nenhuma alteração material. |
| T09 | RF21, RF22, RNF05/09 / D11,D12 | Permissões mínimas, modo avião, intents/atalhos permitidos, tela bloqueada sem vazamento. |
| T10 | RF23, RNF06/11 / D13 | Baixo armazenamento, fila cheia, temperatura, câmera ocupada, interrupção, crash e recuperação. |
| T11 | RF24, RNF08 / D14 | Atualização de APK, migração, rollback, perfis por firmware, smoke test após HyperOS real. |
| T12 | RF25 / D15 | Exportação sem fotos por padrão, relatório legível, hash, privacidade, sem códigos incompreensíveis. |
| T13 | Dependências / B01,B02 | SBOM, licenças/weights/assets, build fixado, auditoria de rede e assinatura. |
| T14 | RF05, RF14, RF27 / B04 | Verificar cor realmente codificada, espaço de cor, áudio, mudanças de modo e estabilidade temporal. |

Cada PR autorizado no futuro deverá mapear requisito→alteração→teste→evidência→risco residual. Estados de teste: NÃO_EXECUTADO, PASSOU, FALHOU, BLOQUEADO, NÃO_SUPORTADO (justificado); nunca converter NÃO_EXECUTADO em PASSOU. Emulador para fluxo e crash básico, aparelho real para capacidade, desempenho e imagem. Aceite visual é do operador. O implementador não pode autoaprovar uma comparação que ele mesmo escolheu. Arquitetura aprovada não garante release; aprovação de release requer gates físicos.

# Parte VI — Governança FSDI, mudança, riscos e retomada

## 22. Registro formal de mudança — CR-AURA-003

**Natureza:** ESTRUTURAL + EVOLUTIVA (classificação principal: ESTRUTURAL). **Severidade:** ESTRUTURAL. **Estado:** EM_ANALISE / RETURN_REQUIRED. **Motivo:** implementação original não atingiu qualidade percebida; SGCam + Aura 2.1 atingiu referência estética; nova intenção inclui vídeo, Motion Photo e UX premium; desejo de reuso Photon. **Fonte:** feedback e amostras do operador em 29/11/2026. **Baseline vigente:** referência externa funcional SGCam + Aura 2.1; não há baseline de produto Aura nativo aprovada. A mudança é aprovada quanto à intenção e à regra de não regressão, não quanto à stack ou arquitetura.

| Artefato anterior | Impacto | Ação e gate reaberto |
|---|---|---|
| Discovery inicial v0.1 | Escopo foto-only e catálogo preliminar superados | Preservar histórico e dados; retornar Etapa 2 e revisar V1. |
| Aura Lab Specification v0.1 | Laboratório de fotos útil como evidência, incompleto para vídeo/motion | Preservar; novos spikes direcionados, sem repetir tudo. |
| Handoff fotográfico v0.2 | Premissa de motor próprio e foco foto-only não autorizam solução ampliada | Suspender handoff antigo para novas mudanças; revalidar requisitos e arquitetura. |
| PRs/implementação anterior | Estado de código atual não reinspecionado; existência não obriga adoção | Preservar branch/commit, não mergear nem apagar; auditoria de reuso depois de recuperar repositório. |
| Aura Estilos 1.0/Clean/Vivid | Estilos preliminares/superados | Arquivar como histórico, não instalar sobre baseline. |
| Aura Estilos 2.1 | Referência protegida | Manter exatamente; somente variantes lado a lado com aprovação. |
| System Spec, Technical Spec, Plan e Handoff de produto | Não liberados para esta nova intenção | Gates Etapas 2–7 reabertos/pendentes; Etapas 8–9 somente após implementação autorizada. |

A mudança exige retorno à **Etapa 2** porque motor, escopo, contratos de vídeo/motion e evidências são decisões de descoberta técnico-estratégica. Etapas 0–1 mantêm intenção e uso pessoal, com atualização de escopo. Classificação proposta: aplicativo Android local, pessoal, mono-operador, processamento multimídia com requisitos fortes de qualidade/tempo real, alta mutabilidade técnica durante pesquisa; criticidade operacional moderada com riscos relevantes de integridade, privacidade e calor, não sistema médico/financeiro/safety-critical. Modo FSDI e intensidade formal a confirmar segundo Core; nesta revisão aplicar rigor alto proporcional ao custo de regressão. Não alegar que uma versão anterior de handoff é autorização presente.

## 23. PPD — Registro de decisões

**FECHADA** significa intenção/contrato de produto explícito, não capacidade já implementada. **PROVISORIA_COM_PLANO** tem fallback seguro, teste e condição de fechamento. **BLOQUEADA** não tem resposta técnica operacional suficiente, impede aprovação. Denominador: 27 decisões relevantes, sem contar subitens; 16 fechadas, 4 provisórias, 7 bloqueadas; provisórias = 14,8% do total (4/27), abaixo do limite de 20% mas bloqueios estruturais impedem avanço mesmo assim. Não transformar bloqueada em provisória para satisfazer percentual. Se precisar implementar hoje, única ação segura é manter SGCam e desenvolver apenas spike de pesquisa após autorização específica.

| ID | Status | Decisão / se fosse agir hoje | Origem, fechamento ou plano |
|---|---|---|---|
| D01 | FECHADA | SGCam+2.1 é baseline protegida; não migrar se inferior. | Operador aprovou e priorizou não regressão. T01. |
| D02 | FECHADA | Alvo único Redmi Note 14 4G 24117RN76L, uso pessoal, frontal/traseira. | Histórico e nova intenção. T03. |
| D03 | FECHADA | Produto unificado deve ter foto e vídeo com qualidade e estilos. | Nova intenção. T05. |
| D04 | FECHADA | Sete estilos originais, nomes pt-BR e arquivos preservados. | XML + aprovação. T02. |
| D05 | FECHADA | Preview de qualidade com estilo ao vivo e seletor rotativo simples. | Operador. T02,T07. |
| D06 | FECHADA | Retrato e noturno como objetivos; desfoque permitido explicitamente. | Histórico. T04. |
| D07 | FECHADA | Máximo zoom/resolução real, sem fabricação de megapixels ou detalhe. | Histórico. T03,T04. |
| D08 | FECHADA | Foto em movimento é objetivo; não pode degradar foto estática. | Operador + não regressão. T06. |
| D09 | FECHADA | Editor não destrutivo, simples, comparar/restaurar, sem obrigação técnica. | Histórico + nova intenção. T07. |
| D10 | FECHADA | IA adaptativa opcional, preferência local; prioridade posterior. | Operador. T08. |
| D11 | FECHADA | Núcleo offline, sem conta/serviços obrigatórios. | Histórico e preferência atual. T09. |
| D12 | FECHADA | Integração Android máxima legítima, sem root ou contorno de segurança. | Histórico e UX. T09. |
| D13 | FECHADA | Proteger persistência e recursos; não aceitar perda silenciosa. | Histórico. T10. |
| D14 | FECHADA | Robustez a HyperOS, perfis versionados e regressão. | Histórico. T11. |
| D15 | FECHADA | Diagnóstico de fácil uso e sem upload/fotos por padrão. | Experiência do Lab. T12. |
| D16 | FECHADA | Não alterar realidade; preservar qualidade sobre IA, interface ou pressa. | Operador. T01,T08. |
| P01 | PROVISORIA_COM_PLANO | Foto SDR JPEG/sRGB e vídeo SDR AVC MP4/AAC como primeiros formatos de teste. | T05,T06 e interoperabilidade; manter foto estática e codec suportado; fechar Technical Spec. |
| P02 | PROVISORIA_COM_PLANO | 1080p30 primeiro benchmark; 60 FPS traseiro só se validado. | R09/T05; fallback 30 ou formato realmente suportado, sem declarar release inferior. |
| P03 | PROVISORIA_COM_PLANO | Motion ~1,5s antes/depois, áudio opcional; bloquear em combinação não suportada. | R09/T06; fallback foto válida; confirmar duração/UX. |
| P04 | PROVISORIA_COM_PLANO | Receita congelada por take, preservar estilo ao alternar modos, Natural inicial. | Testar UX e continuidade; fallback exigir seleção antes de gravar; fechar comportamento de memória da preferência e troca durante gravação. |
| B01 | BLOQUEADA | Motor de foto e licenças: não adotar antes de R01–R08. | Paridade B1 e auditoria de código/weights/assets. |
| B02 | BLOQUEADA | Integração real SGCam/Phantom: não presumir SDK, não copiar motor. | R04, autorização e contrato público verificável, senão rejeitar rota. |
| B03 | BLOQUEADA | Stack concreta, versão/commit, arquitetura e dependências. | R02–R10, evidência de dispositivo, aprovação; sem implementação de produto. |
| B04 | BLOQUEADA | Vídeo com LUT/NR/estabilização e Motion sem regressão. | R07–R09/T05,T06,T14; codificação comprovada e testes físicos. |
| B05 | BLOQUEADA | Limites de desempenho/latência, energia, fila, memória e calibração. | Benchmark físico, revisão de métricas §20; sem promessas. |
| B06 | BLOQUEADA | V1 final, escopo de vídeo de profundidade, persistência de original/receita, opção de áudio motion e fluxos completos. | Confirmar após demonstrar capacidade; não substituir decisões por convenção de stack. |
| B07 | BLOQUEADA | Integração tela bloqueada, intents, câmeras auxiliares e opções específicas de HyperOS. | Teste APIs permitidas; definir limites suportados, sem bloqueio do produto por função impossível se operador aceitar alternativa. |

## 24. CASO — Termos sensíveis e interpretações operacionais

| Termo | Significado usado | Não significa / confirmação |
|---|---|---|
| Premium / igual iPhone | Acabamento perceptível, cor, detalhe, consistência e UX de alto nível | Não equivalência de hardware, óptica ou algoritmo; referência é amostra aprovada. |
| Daqui para cima | Não regressão frente a B1 e evolução somente com evidência | Não exigir que todos os valores de saturação cresçam; preferência prevalece. |
| Motor GCam/SGCam | Cadeia de captura/processamento do app modificado, referência atual | Não SDK disponível; possibilidade de extração não confirmada. B01/B02. |
| Filtro / estilo | Transformação cromática identificável, LUT + base calibrada | Não mero preset de saturação, nem resolução/denoise por si só. |
| Natural | Look Aura aprovado, equilíbrio rico e fiel | Não imagem RAW sem processamento. |
| Cinematográfico | Atributos audiovisuais §12 | Vídeo com bokeh/tracking, Log, ProRes e Dolby Vision são outros requisitos; B06. |
| Foto em movimento | Foto real + clipe do instante, interoperável quando possível | Não slow motion, GIF generativo ou vídeo contínuo; áudio/duração a fechar. |
| Preview de alta qualidade | Visor fluido representando exposição/estilo e composição | Não igualdade absoluta com HDR de fusão. G-PREVIEW. |
| IA adaptativa | Inferência opcional para recomendar/aplicar ajuste preservando conteúdo | Não serviço generativo remoto por padrão, não classificar identidade ou embelezar. |
| Ultra HD / máximo zoom | Maior detalhe efetivo verificável e resolução honesta | Não 108 MP garantidos, zoom óptico fictício ou ganho inventado. |
| Substituir a câmera | Usar Aura no cotidiano e integrar onde Android permitir | Não controlar WhatsApp/tela bloqueada à força. B07. |
| Leve | Uso estável com recursos compatíveis e impacto aceitável | Não limite arbitrário de APK/RAM sem medição. B05. |
| Todos os modos da nativa | Equivalentes cotidianos priorizados conforme intenção | Não promessa de paridade literal de modos OEM inacessíveis; confirmar inventário e V1. B06. |

Termos ainda abertos que mudam escopo: Cinematográfico com profundidade/tracking, paridade com modos OEM, política de gravação ao sair da tela, persistência de original de todas as capturas, áudio de Motion, prioridade/limites de integração Android. Não fazer longa entrevista agora; tratar no momento em que resultados da investigação permitirem escolha real.

## 25. EOSR, CAC e riscos principais

| Risco | Impacto | Tratamento/negativo | Evidência/gate |
|---|---|---|---|
| RSK01 Regressão foto ao trocar motor | Crítico ao objetivo | B1 imutável, comparação controlada, parar migração | T01/G-FOTO |
| RSK02 LUT portado com ordem/gamut errados | Alto | Testes de patches/rampas, não aplicar em log sem conversão | T02 |
| RSK03 Licença ou origem duvidosa de código/modelo | Alto | Auditoria por commit, SBOM, excluir/rejeitar componente | T13 |
| RSK04 MediaTek incompatível com otimização Qualcomm | Alto | Testar CPU/GPU/delegate, não presumir NPU | R06–R09 |
| RSK05 Vídeo granulado, flicker, ghosting, A/V drift | Alto | Benchmark 30/60, NR motion-aware, arquivo codificado | T05,T14 |
| RSK06 Motion disputa recursos com HDR estático | Alto | Medir combinações, desabilitar afetado, foto preservada | T06 |
| RSK07 OOM, calor, bateria, fila sem limite | Alto | Pool/buffers, governador, stress, abortar com segurança | T10/G-OPS |
| RSK08 Perda/corrupção de mídia, cache ou assinatura | Alto | Persistência recuperável, atomicidade, rollback/migração | T10,T11 |
| RSK09 Rede oculta, imagens pessoais, logs sensíveis | Alto | Modo avião, auditoria de permissões/tráfego, opt-in export | T09,T12,T13 |
| RSK10 HyperOS atualiza e quebra rota | Alto | Redetecção, smoke, versionamento, fallback | T11 |
| RSK11 UI rica em controles técnicos | Médio | Fluxos de tarefas, sem menus técnicos na rotina | T07 |
| RSK12 Teste enviesado / foto iPhone de outra cena | Alto | Cegamento, pareamento, holdout, declarar limitações | T01/T05 |
| RSK13 IA remove detalhes reais | Alto | Comparação, original, fallback determinístico, rejeitar | T08 |
| RSK14 XML parece válido mas perfil não é efetivo | Alto | Validar resultado físico por perfil/câmera; não só parse | T02/T03 |
| RSK15 Interceptação de câmera de terceiros / lockscreen | Alto | APIs públicas, não root, não expor galeria privada | T09 |
| RSK16 Reutilização prematura de código Aura antigo | Médio | Auditoria, reuso seletivo, manter histórico | R02,R10 |

EOSR: credenciais e billing não aplicáveis ao núcleo offline/mono-operador; chaves de assinatura e credenciais CI são aplicáveis à engenharia e devem ficar fora do pacote; IA online não autorizada; não há sincronização multiusuário, porém concorrência câmera/encoder/jobs/mídia é crítica; storage e backup/migração aplicáveis; dependências e licenças críticas; segurança/privacidade/recuperação aplicáveis; integração Android limitada pelo sistema; operação futura em firmware mutável. Não confundir ausência de backend com ausência de riscos.

CAC local: (1) hipótese falsa de que LUT igual reproduz foto inteira refutada pelo espaço/ISP; (2) querer app único não autoriza perda de baseline; (3) aparência premium não é métrica de hardware; (4) documentação Photon não prova execução física, incluindo vídeo/IA; (5) áudio, motion e efeitos não podem reabrir captura insegura; (6) gate do Lab por conclusão de aquisição não prova qualidade; (7) release por número de features é insuficiente; (8) código público não é licença irrestrita; (9) 60 FPS pode afetar ruído e deve ser investigado, não assumido causa; (10) exigir todos os recursos na primeira tranche pode induzir uma V1 ilusória. Achados 1–10 tratados com requisitos negativos e/ou bloqueios, não resolvidos empiricamente até os testes.

## 26. Validação de consistência da descoberta (Etapa 3 — pré-avaliação, não aprovação)

| Cruzamento | Situação | Consequência |
|---|---|---|
| Objetivo × baseline | Consistente, prioridade expressa | D01 fechado; G-FOTO obrigatório. |
| V1 antiga × nova intenção | Contradição resolvida quanto à intenção, escopo mínimo não fechado | CR-AURA-003; B06. |
| Estilo × preview × vídeo | Coerente funcionalmente, efeito codificado não provado | B04, T02/T05. |
| Motion × qualidade foto | Conflito de recursos previsível | Fallback foto, B04. |
| Offline × IA upstream | Pode conflitar | Excluir online, licença/benchmark local, B01/B03. |
| Permissões × captura/galeria/lockscreen | Mínimo proposto, regras do SO limitam | B07. |
| Stack × MediaTek | Compatibilidade incerta | B01,B03,B05. |
| Persistência × editor × espaço | Contratos negativos definidos, política final aberta | B06. |
| Evidências × alegação de qualidade | Aprovação estética real, sem ensaio controlado | Não afirmar equivalência geral; R08. |
| PPD × gates | 14,8% provisórias; 7 bloqueadas | Gate fechado por decisão estrutural, não por percentual. |

Cenários críticos simulados: pessoa se move em HDR → rejeitar quadros inconsistentes, fallback e informar quando necessário; áudio negado → vídeo silencioso explícito; LUT inválido → não publicar com estilo errado; motion falha após foto → manter foto; câmera muda com fila → receita do job permanece; app interrompido → não corromper gravação/original; app atualizado → preservar mídia/perfil; candidato perde qualidade → continuar SGCam, sem migração. Esses cenários são contratos/propostas de descoberta, não testes executados.

**Saída Etapa 3:** `RETURN_TO_DISCOVERY` (bloqueios técnicos). Aptos à futura System Spec: D01–D16, RF01–25 na medida das decisões fechadas, contratos negativos de fidelidade, privacidade e persistência. Technical Spec: ainda não apta a fechar motor, stack, pipeline, dependências, limites de desempenho e persistência. Necessário executar investigação R01–R10, fechar B01–B07 ou rejeitar explicitamente capacidades condicionais com aprovação do operador; depois revalidar. Não promover a Etapa 4 por existência deste arquivo.

## 27. Roteiro de evolução do projeto (não Implementation Plan aprovado)

1. **Congelamento e pesquisa:** proteger pacote 2.1; auditar Photon bjzhou, SGCam e alternativas legais; obter evidência negativa e mapa de componentes; não alterar código do produto.
2. **Spike de compatibilidade:** após spec de spike e handoff explícito, testar upstream separado, LUTs exatos, capacidades do aparelho, exportação automatizada e sem fotos por padrão. Produzir matriz comparativa com B0/B1.
3. **Gate foto:** se Photon/rota aberta não atingir baseline, estudar divergências de captura/ISP/color pipeline em hipóteses limitadas. Se paridade não for demonstrável, manter SGCam; não forçar migração para obter UI.
4. **Gate vídeo e preview:** validar arquivo final e visor com LUT, NR e qualidade comparável/superior à nativa, 30 FPS como primeira referência, testar estabilidade e recursos; considerar backend alternativo público só se necessário.
5. **Motion:** validar clipe e foto simultâneos com não regressão estática. Formato interoperável e fallback.
6. **Fechar descoberta → validação → System Spec e Technical Spec separadas → crítica adversarial consolidada (Etapa 5) → Implementation Plan (Etapa 6) → handoff (Etapa 7)**. O aplicativo próprio só começa quando esses gates aplicáveis estiverem liberados. Não trocar ordem por conveniência. Spikes externos autorizados são evidência, não produto aprovado.
7. **Entrega incremental externa:** primeiro integrar captura comprovada e catálogo de estilos, depois interface, vídeo/motion e galeria; ordem final definida pelo plano aprovado. Não chamar protótipo parcial de release. CI, testes unitários/instrumentados, APK verificável, PR sem merge automático por padrão, teste físico guiado.
8. **IA opcional:** avaliar apenas depois do núcleo utilizável; se não houver ganho/recurso, remover sem bloquear câmera. 
9. **Conformidade Etapas 8–9:** confrontar evidência com requisitos e gates, classificar falhas, repetir regressões e aprovação do operador. Gestão de mudança Etapa 10 se nova evidência alterar baseline. Não corrigir código no papel do arquiteto.

**Definition of Done candidata para produto final:** um único app instalável, sem root e sem alterar a SGCam, funcionamento offline, sete estilos nativos em foto/vídeo/preview, paridade fotográfica demonstrada, vídeo melhor percebido que nativa sob protocolo, motion funcional sem regressão, interface simples em pt-BR com seletor rotativo, editor mínimo não destrutivo, integridade e recursos aceitáveis, evidência física rastreável, dependências licenciadas, processo de atualização e rollback. Funcionalidades condicionais identificadas sem falsos controles. IA não bloqueia entrega. Nenhum gate é considerado passado nesta revisão, salvo integridade local dos arquivos e aceitação estética observacional da referência.

## 28. Fontes externas verificáveis e artefatos históricos

Fontes públicas consultadas em 29/11/2026; documentação e release notes podem mudar. Os links são pontos de partida para auditoria; pin de commit/versão exigido. Não são benchmarks do Redmi.

- S01 Xiaomi Brasil — especificações Redmi Note 14: https://www.mi.com/br/product/redmi-note-14/specs/ (hardware e vídeo comercial).
- S02 bjzhou/PhotonCamera — https://github.com/bjzhou/PhotonCamera (README, tecnologia, recursos declarados, licença com exceções).
- S03 releases bjzhou — https://github.com/bjzhou/PhotonCamera/releases (v1.29.1/ce0581b abreviado; relatos de LUT/vídeo, IA no editor e correções).
- S04 discussão de nomes dos projetos — https://github.com/bjzhou/PhotonCamera/issues/42 (distinguir projetos independentes).
- S05 Shamim GCam — https://www.celsoazevedo.com/files/android/google-camera/dev-shamim/ e https://www.celsoazevedo.com/files/android/google-camera/f/configs-shamim-04/ (distribuição e configs, não SDK).
- S06 SGCam V5 — https://www.celsoazevedo.com/files/android/google-camera/dev-shamim/f/dl67/ (LUT por perfil).
- S07 SGCam V9 — https://www.celsoazevedo.com/files/android/google-camera/dev-shamim/f/dl71/ (suporte CUBE).
- S08 SGCam V24 — https://gcambrasil.com.br/devs/shamim/changelog250723/ (variante V24; confirmar build instalada).
- S09 eszdman/PhotonCamera — https://github.com/eszdman/PhotonCamera (licença GPL, projeto distinto).
- S10 Android CameraEffect — https://developer.android.com/reference/androidx/camera/core/CameraEffect (alvos preview e vídeo).
- S11 Android Motion Photo 1.0 — https://developer.android.com/media/platform/motion-photo-format (formato e metadados).
- S12 Android 11 behavior changes — https://developer.android.com/about/versions/11/behavior-changes-11 (restrições de intents de câmera).
- S13 Android MediaStore — https://developer.android.com/reference/android/provider/MediaStore (integração pública de mídia).
- S14 Hasinoff et al. (2016), Burst Photography for High Dynamic Range and Low-light Imaging on Mobile Cameras — https://research.google/pubs/burst-photography-for-high-dynamic-range-and-low-light-imaging-on-mobile-cameras/ (referência científica histórica; também consta no dossiê anterior).
- S15 Google Research, HDR+ with Bracketing — https://research.google/blog/hdr-with-bracketing-on-pixel-phones/ (referência histórica; validar acesso e condições na pesquisa aprofundada).
- S16 Gharbi et al. (2017), Deep Bilateral Learning for Real-Time Image Enhancement — https://research.google/pubs/deep-bilateral-learning-for-real-time-image-enhancement/ ; https://groups.csail.mit.edu/graphics/hdrnet/ ; https://github.com/google/hdrnet (código de pesquisa arquivado, avaliar dependências/pesos/licenças).
- S17 Camera2 — https://developer.android.com/reference/android/hardware/camera2/CameraCharacteristics e https://developer.android.com/reference/android/hardware/camera2/CameraDevice (capabilities e sessões; referência histórica a reconfirmar no commit/SDK adotado).

**FSDI:** skills base, gestão de mudança, descoberta guiada, validação da descoberta, System Spec e Technical Spec foram lidas nesta revisão. O acesso ao Core e aos arquivos normativos complementares referenciados pelas skills falhou; não se pode garantir conformidade integral com templates/Core indisponíveis. A estrutura deste documento respeita os invariantes visíveis, mas é um dossiê portátil de descoberta e especificação candidata, não uma fusão normativa de System Spec/Technical Spec/Plan/Handoff. Recuperar os arquivos oficiais do FSDI antes de aprovação formal.

## 29. Estado mínimo de continuidade

```yaml
project: Aura Camera
revision: 0.3.0-candidata
current_stage: 2 (retorno disciplinado da etapa 10; etapa 3 preliminar RETURN_TO_DISCOVERY)
current_role: Arquiteto de software e editor de especificacoes
mode: a confirmar conforme Core; descoberta tecnico-estrategica
intensity: rigor alto proposto, nao classificacao normativa confirmada
artifacts_and_versions:
  - SGCam 8.5.300 V24 + Aura_Estilos_2.1.xml + LUTs 2.0 (baseline protegida)
  - Aura-Camera-Scientific-Technical-Discovery-v0.1 (historico)
  - Aura-Lab-Specification-v0.1 (historico experimental)
  - Aura-Photographic-Standard-Handoff-v0.2 (historico, nao autoriza nova implementacao)
  - Aura Camera Especificacao Mestra 0.3.0-candidata (este pacote)
closed_decisions: D01-D16
provisional_decisions: P01-P04
blocked_decisions: B01-B07
provisional_ppd_percent: 14.8
open_caso_terms: [cinematografico_com_profundidade, paridade_OEM, original_e_receita, audio_motion, gravacao_background, integracao_Android]
open_eosr_surfaces: [licencas_assets, desempenho_MediaTek, captura_concorrente, persistencia, seguranca_rede, firmware]
unresolved_cac_findings: [paridade_foto, formato_LUT, motor_SGCam, video_real, motion_sem_regressao, dependencia_IA]
gate_status: BLOCKED_FOR_PRODUCT_SPEC_AND_IMPLEMENTATION
pending_return: etapa_2_pesquisa_R01_R10
recommended_next_skill: fsdi_descoberta_guiada
recommended_next_stage: etapa_3_apos_evidencia_e_fechamento_dos_bloqueios
```

**Próxima ação concreta em um chat novo:** iniciar investigação R01–R05, começando por auditoria do Photon Camera de bjzhou fixada em um commit e verificação da cadeia/licença SGCam. Ler anexos reais, não inventar chaves ou capacidade. Formular uma proposta de spike físico curta e reprodutível R06–R09 para aprovação posterior; não pedir ao operador que escolha entre tecnologias antes de existir evidência. Preservar a SGCam/Aura 2.1 intacta. Esta revisão autoriza planejamento e pesquisa, não implementação de produto nem aprovação automática de um handoff.

# Anexos incluídos no pacote

- `baseline/`: XML Aura 2.1; sete PNGs exatos; Natural 2.0, referência exportada, TrueShot inicial, README original. Instalação da referência requer o APK SGCam do próprio operador, que não está incluído.
- `referencia_visual/`: amostras pessoais selecionadas do teste final, sem imagens do amigo/familiares e sem selfies sem camisa. Uso privado; não publicar nem reutilizar em treinamento. Ordem de estilos é interpretação da sequência; ver índice.
- `evidencias/`: relatório Camera2 Info e duas sessões de Lab sem imagens; hashes internos conferidos.
- `historico/`: documentos anteriores e presets experimentais disponíveis, mantidos sem alterações e claramente subordinados a esta revisão. Não incluem repositório privado nem código/PR da implementação atual, que não foi auditado.
- `MANIFESTO_SHA256.txt`: integridade byte a byte dos arquivos incluídos, exceto o próprio manifesto. Não comprova autoria nem segurança de binários de terceiros.

**Encerramento:** a Aura não precisa superar um iPhone em todas as condições nem produzir um novo motor proprietário para justificar sua existência. Precisa preservar o resultado fotográfico já aprovado, combinar recursos de software confiáveis e oferecer uma experiência única melhor para o Redmi específico. Se a integração não conseguir preservar a fotografia, a decisão correta é manter a referência e continuar apenas pesquisa que possa reduzir o risco. O projeto é orientado a qualidade real, não à quantidade de componentes ou à pressa de entregar um APK.
