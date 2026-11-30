# RedaLab Demo

Versão leve e independente para demonstração local e preparação para Android. Não utiliza Base44, Supabase, API ou servidor de autenticação.

## Requisitos
- Node.js 20 ou superior
- npm

## Executar localmente
```bash
npm install
npm run dev
```
Abra o endereço mostrado pelo Vite. Para testar em um celular na mesma rede Wi-Fi, use o endereço de rede informado pelo Vite.

## Gerar versão web
```bash
npm run build
npm run preview
```

## Preparar Android (APK)
Instale o Android Studio e configure o SDK Android. Depois:
```bash
npm install
npm run android:add
npm run android:sync
npm run android:open
```
No Android Studio, aguarde a sincronização do Gradle e use Build > Build Bundle(s) / APK(s) > Build APK(s).

## Funcionalidades da demonstração
- Acesso simulado como aluno ou corretor, sem senha.
- Aluno pode escrever e enviar redação.
- Redação enviada aparece na fila do corretor.
- Corretor pode atribuir notas de 0 a 200 em cada uma das cinco competências e escrever comentário.
- Nota e comentário ficam visíveis no histórico do aluno.
- Dados são persistidos no localStorage deste navegador/dispositivo.
- Dois textos de exemplo são carregados na primeira execução.

## Limitações
É um protótipo didático. Login não é seguro, não há sincronização entre dispositivos, upload de foto, correção automática ou avaliação oficial do ENEM. A troca aluno/corretor ocorre encerrando a sessão e escolhendo outro perfil na tela inicial. O armazenamento local pode ser apagado pelo usuário ou pelo sistema.

## Estrutura
```text
src/
  main.jsx       # interface, navegação e fluxo de demonstração
  style.css      # estilos responsivos
public/          # arquivos estáticos (reservado)
index.html       # ponto de entrada
vite.config.js   # build web
capacitor.config.json
```
