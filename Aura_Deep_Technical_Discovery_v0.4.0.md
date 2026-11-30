# Aura Camera — Deep Technical Discovery v0.4.0

**Registro investigativo aditivo à Especificação Mestra v0.3.0 | FSDI v3.3 | Etapa 2 | 29/11/2026 (Brasil)**

Estado: investigação documental parcial. Gate de descoberta aberto/bloqueado. Não é Technical Spec aprovada, autorização de implementação ou substituição da baseline.

## 1. Objetivo e método

Preservar a qualidade aprovada de SGCam 8.5.300 V24 + Aura 2.1 e investigar caminhos para aplicativo único: sete estilos, visor em tempo real, vídeo cinematográfico com redução de ruído, Motion Photo, retrato, editor e IA local opcional. O alvo exclusivo inicial é Redmi Note 14 4G (24117RN76L, tanzanite), Android 15/HyperOS, Helio G99 Ultra, Mali-G57 MC2, 8 GB RAM física e 256 GB. O pacote mestre v0.3.0 foi reaberto; o protocolo §14 e PPD § correspondente permanecem normativos para esta pesquisa. Nenhum código de produto alterado.

Distinções de evidência: **F** = arquivo/fonte diretamente inspecionado; **D** = declaração do projeto ou relato de issue; **I** = inferência/candidato; **P** = pendente de teste. A revisão 1.29.1 (release de 26/11/2026) aponta para ce0581b5a3a535d062957eec7fb3415747084516. O checkout integral desse SHA não foi possível: a tentativa de acesso Git falhou por DNS; consultas raw fixadas falharam em parte. Os arquivos de main e listagens indexadas acessíveis são uma amostra, não um snapshot uniforme. Não houve compilação nem execução física do Photon. O material normativo complementar do Core FSDI já havia sido reportado indisponível; as skills base/discovery foram consultadas. Não declarar auditoria integral concluída.

## 2. R01 — congelamento da referência

F: ZIP mestre com 34 entradas, teste de integridade ZIP sem erro. XML `baseline/Aura_Estilos_2.1.xml`, SHA-256 c4e809934f0bc972b7ad5e84e2b2a881255e9e1c962162e432fcdb6bd1aac408, 1.621 entradas e 28 associações LUT/perfil (7 estilos × 4 IDs). Os sete PNGs originais são atlas RGB de 512×512, organizados em 8×8 tiles de 64×64, 64³ amostras, conforme a documentação do pacote. Seus hashes são mantidos no manifesto da especificação mestre. Preservar bytes, nomes, intensidades e associações; não importar XML de versões anteriores sobre a baseline. Manter o aplicativo instalado e seus dados. Não redistribuir o APK.

P: variante, packageName, versão efetiva, assinatura e hash do APK instalado ainda não verificados; colher metadados sem root, se possível. O site da SGCam lista múltiplas variantes; versão de família não identifica sozinha o APK.

**Correção da v0.3.0 / resposta anterior sobre FPS:** XML possui `pref_videoFrameRate_key=60` mas também `pref_video_fps_key=FPS_30` e outros parâmetros de vídeo a 30, intervalo AE 15–30 e resolução 1080p. O FPS efetivo é indeterminado; a configuração isolada não explica a granulação. Medir vídeo original, timestamps, resolução, exposição e frames efetivamente codificados. Não modificar baseline para experimentar.

O relatório Camera2 e evidências Aura Lab sustentam acesso declarado a RAW frontal ~5 MP e traseiro 12 MP nas configurações consultadas, não a resolução nominal integral, e não comprovam qualidade. O JPEG/preview/captura nativa e os resultados estéticos devem ser comparados fisicamente.

## 3. R02 — auditoria parcial do Photon bjzhou

F: `settings.gradle.kts` declara :app; `app/build.gradle.kts` mostra minSdk 30, compile/target 36, Java 17, NDK 29, CMake 3.22.1, arm64-v8a. Kotlin/Compose, Room, DataStore, Coil, Media3, OkHttp, dependências Bugly (variantes) e Google Billing (variante Google); LiteRT CPU/GPU 2.3.2. Android 15 atende minSdk, o que não prova funcionamento das câmeras ou aceleração. Os nomes de pacotes alternativos do upstream não devem ser adotados para imitar apps OEM. Aura terá identidade própria; sem root, bypass de HAL ou desativação de proteções.

F: manifesto consultado declara CAMERA, RECORD_AUDIO, INTERNET, ACCESS_NETWORK_STATE, localização, permissões de mídia e sensores; largeHeap e backup habilitados; existem providers exportados relacionados a integração MGC. Presença de permissão/dependência não é prova de envio de dados. Exige auditoria de uso e fluxo de dados, isolamento/remoção do que não é essencial, backup intencional, proteção de URI, armazenamento privado e acesso mínimo. Para uso offline, nenhuma rede/telemetria/billing é necessária no caminho principal. Não introduzir processamento remoto ou upload de fotos sem decisão explícita.

| Subsistema | Evidência | Disposição candidata |
|---|---|---|
| Camera2Controller, CameraDiscovery, MultiFrameExposurePlanner | F: nomes em listagens; implementação interna incompleta | Adaptar após auditoria física e código |
| MultiFrameStacker, GlesYuvStacker, GlesMgcRawFusion, OglBokehProcessor | F: nomes; não auditoria completa dos kernels | Investigar; bloquear partes de origem incerta |
| LutConverter, parsers PLUT/CUBE | F: leitura dos conversores/parsers | Candidato a reuso se licença confirmada; teste de domínio/cores |
| VideoRecorder, RealtimeVideoRenderer | F: corpo do fluxo de renderização e encoder | Adaptar, prioridade alta |
| MotionPhotoWriter, CircularSampleRecorder, HardwareLutVideoRenderer, GoogleLivePhotoCreator, LivePhotoRecorder | F: nomes/listagem; P: funcionamento e estrutura do arquivo | Investigar antes de aceitar |
| PhantomService, providers MGC | F: nomes/manifesto; contrato não verificado | Não assumir compatibilidade SGCam |
| UI, galeria, IA local | F: diretórios e dependências; D: capacidades anunciadas | Reuso seletivo, interface simplificada, IA posterior |

### LUTs

F: `LutConverter.kt` interpreta atlas quadrado em tiles, vermelho/verde dentro e azul nos tiles, compatível estruturalmente com a descrição e arquivos Aura; conversão para LUT 3D e metadados de domínio de cor/transferência; parser CUBE existente. P: interpretação vertical, quantização/interpolação, intensidade, espaço de cor efetivo, ordem das operações, foto/preview/vídeo e ausência de dupla aplicação. Teste sintético com rampas RGB, cinzas, primárias e identidade, depois sete arquivos exatos. A mesma LUT em pipelines diferentes não implica equivalência visual.

### Vídeo e preview

F: VideoRecorder constrói RealtimeVideoRenderer com superfície de entrada do codec e camadas de cor; renderizador usa EGL/texture OES de câmera e encaminha saída ao MediaCodec. Isso é evidência de arquitetura capaz de gravar cor processada, não mera sobreposição de interface. P: teste de arquivo final (não só visor), consistência SDR/sRGB/Rec.709 conforme formato, faixa YUV correta, áudio/sincronia, FPS e temperatura. Não foi provada redução de ruído temporal do vídeo, estabilização equivalente à nativa, ou equivalência HDR em preview. As extensões Camera2 oficiais tratam preview/foto, não gravação de vídeo; testar disponibilidade OEM. Não replicar o pipeline HDR+ de foto em cada frame de vídeo sem análise de desempenho.

Priorizar 1080p30 SDR; 60 FPS opcional só após teste. Em 30 FPS há 33,3 ms por quadro; em 60, 16,7 ms. Orçamento inclui renderização/cópias e não garante latência total. Reduzir transferências CPU/GPU, reutilizar buffers, processamento leve por frame; evitar IA generativa. NR espacial e cromática primeiro, temporal motion-aware apenas se não criar rastros, perda de textura ou queda de FPS; EIS só onde validado. Não prometer 4K, Dolby Vision, Log, ProRes ou modo cinematográfico com foco de profundidade. Cinematográfico no escopo inicial significa estética, cor, exposição estável, movimento fluido, áudio e redução de ruído; profundidade é outra investigação.

### Motion e IA

Motion Photo requer buffer circular, sincronização foto/vídeo/áudio, arquivo interoperável e fallback de foto estática; o padrão Android/Google tem especificação XMP, a compatibilidade com Live Photo Apple não é automática. As classes identificadas não demonstram suporte simultâneo no Redmi. Primeiro validar Natural, depois estilos no clipe e foto, sem dupla aplicação. Áudio opcional conforme P03. IA local: medir delegate CPU/GPU, RAM/latência/energia, modelos e licenças; não presumir NPU. Usar modelos pequenos apenas se ganho observado. Não bloquear foto sem IA.

## 4. R03 — proveniência e licenças (bloqueio crítico)

F: licença principal Apache-2.0 com ressalvas de recursos/terceiros. O CMake referencia binários `mgc_full_resolution_denoise_capsule.bin`, `mgc_demoire_capsule.bin`, recursos de RAISR e scripts de extração, verificações SHA obrigatórias e integração em `my-native-lib`. Não foi possível rastrear integralmente a origem e licença dos blobs; alguns caminhos de documentação/script não estavam acessíveis. Não afirmar violação, mas a licença principal não comprova direito de reutilizar tudo. Não compilar/executar scripts de extração nem copiar blobs para Aura enquanto a proveniência não for esclarecida. Investigar alternativa anterior ou módulos isoláveis e legalmente independentes.

Necessário: SBOM fixada em SHA, inventário por dependência/asset/weight/shader/font/binário, origem e licença, aviso NOTICE quando aplicável, identificação de modificações e obrigações de distribuição, análise de scripts, rede e build reproduzível. Rever origem do TrueShot e direito de redistribuição dos presets; uso pessoal não autoriza automaticamente redistribuir APKs ou bibliotecas de terceiros. Não copiar identidade visual/marcas Apple ou Google. O eszdman/PhotonCamera (projeto distinto) é candidato secundário GPL-3.0-or-later; distribuição de derivados implica obrigações próprias, verificar componentes individualmente. Manter separado até decisão.

## 5. R04 — SGCam

Não foi encontrada evidência pública de um SDK de fotografia SGCam suportado para integração em aplicativo independente. Isso não é prova de inexistência absoluta. A documentação pública descreve configurações por lente/perfil, LUT, bibliotecas e libpatcher, não uma API estável de captura/engine. A pesquisa HDR+ do Google descreve fusão de quadros, mas não concede SDK/reutilização de binários. As estruturas Phantom/MGC do Photon podem ser investigadas como integração específica, não como prova de compatibilidade SGCam 8.5.300. Não extrair motor proprietário, copiar APK, usar reflexão em API privada ou simular pacote para contornar restrições. Consultar mantenedores caso exista API/autorização documentada; se não houver, rejeitar integração direta como rota de produto. SGCam continua controle e fallback de uso, não engine embutida confirmada.

Android 11+ restringe intents implícitos de captura a apps de câmera do sistema em cenários documentados; o chamador pode selecionar app explicitamente. Apps que implementam sua própria câmera podem não chamar Aura. Atalho de lockscreen depende de OEM/sistema. Sem garantia de substituição universal; validar HyperOS e negociar limites B07. Não pedir root como solução.

## 6. R05 — comparação preliminar

| Rota | Vantagem | Bloqueio/desvantagem | Decisão candidata |
|---|---|---|---|
| SGCam + Aura 2.1 | Controle estético aprovado, existente | Vídeo/preview e UI limitados; sem SDK verificado | Manter intacto |
| Photon bjzhou (fork) | LUTs, renderização de vídeo e infraestrutura integrada | Blobs/licenças, MediaTek, build e equivalência | Primeiro candidato após auditoria |
| Reuso seletivo Photon | Menos dependências e controle | Pode perder fusão/qualidade e exigir mais engenharia | Segunda rota se isolável |
| eszdman PhotonCamera | Motor aberto distinto e histórico de computação | GPL, UI/vídeo/LUT e hardware não verificados | Comparador secundário |
| Camera2/CameraX + OEM/extensions | APIs oficiais e controle de UI | HDR/foto e vídeo não equivalentes por definição; funções OEM limitadas | Alternativa para spike se necessário |
| Aura original do zero | Controle total | Alto custo, regressão observada | Não priorizar |

### Evidência negativa de hardware

Relatos públicos do Photon #83 (Redmi Note 15 Pro 4G/MT6789, falha RAW Pro 1.28.5), #90 (Helio G200, Mali-G57 MC2, 8 GB, congelamento e demora após foto; relato de melhora depois de correção, de ~10–11 s para ~4 s), #93 (modo noturno experimental, ruído verde e lag) e #84 (vídeo Xiaomi 14) são alertas, não resultados deste Redmi. Não inferir equivalência entre chips; medir. Evitar depender de GPU delegate ou shaders sem fallback testado. A temperatura, throttling e estabilidade sob sequência de capturas são riscos reais a investigar.

## 7. Próximo experimento — proposta, não autorização

Pré-condição: concluir auditoria fixada e verificar licenças/proveniência (R02–03). Depois R06: build upstream intacto, reproduzível, separado do app referência, hash/assinatura, permissões auditadas, sem dados privados; verificar fumaça, câmera frontal/traseira, captura, salvamento e offline. Não instalar APK de procedência incerta nem modificar referência. Somente após aprovação explícita de spec de spike e handoff limitado.

R07–R09: teste curto controlado, com três cenas (cubo/brinquedo colorido; retrato vestido/ambiente constante; janela ou áreas claras/escuras), mesma distância, iluminação, proporção e modo; registrar câmera, app/versão, estilo, resolução e EXIF. Fazer três repetições por condição inicialmente; ampliar luz diurna/noite e movimento na segunda rodada. B0 nativa, B1 SGCam Aura 2.1, B2 Photon original, B3 Photon + LUT exata, B4 apenas se otimização autorizada. Separar qualidade de imagem base e LUT. Comparação cega preferencialmente com originais, não screenshots recompactados. Não exigir 226 arquivos do usuário. Vídeo 1080p30, 10 segundos cada, cena estática e panorâmica lenta; medir timestamps/frame drops, granulação cromática/temporal, estabilidade, exposição e áudio. Motion: integridade JPEG, clipe e metadados, reprodução e fallback.

Medições: latência de captura e renderização p50/p95, FPS real, PSS/heap, filas, temperatura/energia em sequência, perda de fotos, crash/ANR, cor de neutros, clipping e textura. Limiares finais sujeitos à aprovação/benchmark, não prometer números fictícios. Gate estético: operador não aceita regressão material frente B1 para foto e B0 para vídeo. Se falhar, manter B1; iterar uma hipótese de cada vez e registrar diferenças. Se não resolver, interromper migração. UI somente protótipo até viabilidade confirmada. Não enviar imagens privadas a serviços externos.

## 8. Governança e estado

R01 parcial; R02 parcial; R03 bloqueado; R04 parcial (não comprovada API); R05 matriz preliminar; R06–R10 pendentes. PPD original: 16 fechadas, 4 provisórias com plano (14,8% de 27), 7 bloqueadas B01–B07. Nenhuma reclassificada sem evidência/validação. Riscos novos: origem de blobs, variantes/assinaturas, providers exportados e dependências de rede, limitações GPU em dispositivos relacionados, conflito de parâmetros FPS. CASO: compatível estruturalmente ≠ visualmente idêntico; cinematográfico ≠ Dolby/ProRes; integração ≠ substituição forçada; local ≠ ausência comprovada de telemetria. CAC: rejeitar conclusões por README, por LUT idêntica ou por testes de outro aparelho; não tratar foto e vídeo como mesmo pipeline. EOSR: cadeia de suprimentos, backup, URI/permissions, recuperação de captura, logs privados, energia e licenças. Ação segura hoje: preservar SGCam/Aura 2.1 e completar auditoria; nenhuma implementação do produto. Etapa 3 não autorizada; encaminhar evidências de volta à descoberta, depois validação independente.

## 9. Fontes para reprodução

- Especificação Mestra v0.3.0: `AURA_CAMERA_ESPECIFICACAO_MESTRA.md`, §§14, 19–20, PPD, manifesto e anexos originais. Este relatório deve acompanhá-la, não substituí-la.
- Photon bjzhou: https://github.com/bjzhou/PhotonCamera ; https://github.com/bjzhou/PhotonCamera/releases ; revisão de referência https://github.com/bjzhou/PhotonCamera/commit/ce0581b5a3a535d062957eec7fb3415747084516 (checkout não concluído).
- Arquivos inspecionados em main: https://github.com/bjzhou/PhotonCamera/blob/main/app/build.gradle.kts ; https://github.com/bjzhou/PhotonCamera/blob/main/app/src/main/AndroidManifest.xml ; https://github.com/bjzhou/PhotonCamera/blob/main/app/src/main/cpp/CMakeLists.txt ; https://github.com/bjzhou/PhotonCamera/blob/main/settings.gradle.kts ; código Kotlin (LutConverter, VideoRecorder, RealtimeVideoRenderer), listagens de camera, processor, livephoto, phantom, lut e video no repositório. Reabrir em SHA fixado antes de usar como norma.
- Issues: https://github.com/bjzhou/PhotonCamera/issues/83 ; https://github.com/bjzhou/PhotonCamera/issues/90 ; https://github.com/bjzhou/PhotonCamera/issues/93 ; https://github.com/bjzhou/PhotonCamera/issues/84 .
- SGCam: https://www.celsoazevedo.com/files/android/google-camera/dev-shamim/ (versões/changelogs, não SDK). Google Research HDR+: https://research.google/pubs/burst-photography-for-high-dynamic-range-and-low-light-imaging-on-mobile-cameras/ .
- Licença Apache: https://www.apache.org/licenses/LICENSE-2.0 ; PhotonCamera distinto: https://github.com/eszdman/PhotonCamera .
- Android 11 e intents: https://developer.android.com/about/versions/11/behavior-changes-11 ; extensões: https://developer.android.com/media/camera/camera2/extensions-api ; Motion Photo: https://developer.android.com/media/platform/motion-photo-format .

Fim do registro. Não contém código de implementação; versão 0.4.0 identifica a pesquisa, não uma nova baseline de software.
