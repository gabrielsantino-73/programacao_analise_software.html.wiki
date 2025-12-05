Welcome to the programacao_analise_software.html wiki!
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Visualização do Repositório</title>
<style>
body { font-family: Arial, sans-serif; background: #f6f8fa; margin: 0; padding: 20px; }
.container { max-width: 900px; margin: auto; background: #fff; padding: 20px; border-radius: 8px; }
h1 { color: #24292e; }
.folder { color: #0366d6; cursor: pointer; margin-left: 20px; }
.file { color: #24292e; margin-left: 40px; }
.readme { border-top: 1px solid #e1e4e8; margin-top: 20px; padding-top: 20px; }
</style>
</head>
<body>
<div class="container">
  <h1>Repositório: Capacitação em Programação</h1>
  <div id="repo-structure"></div>
  <div class="readme" id="readme-content"></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
<script>
// Simulação da estrutura do repositório
const repo = [
  { type: 'folder', name: 'docs', children: [
      { type: 'file', name: 'overview.md', content: "# Visão Geral\nEste é o README do projeto." },
      { type: 'file', name: 'arquitetura.md', content: "# Arquitetura\nDescrição da arquitetura." }
  ]},
  { type: 'folder', name: 'app_mobile', children: [
      { type: 'file', name: 'main.dart', content: "// Flutter App Main" }
  ]},
  { type: 'file', name: 'README.md', content: "#
