<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trabalho Escolar Editável</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #f1f5f9;
      --paper: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --accent: #eff6ff;
      --danger: #dc2626;
      --shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
    }

    body.dark {
      --bg: #0b1120;
      --paper: #111827;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #1e293b;
      --primary: #3b82f6;
      --primary-hover: #60a5fa;
      --accent: #1e293b;
      --shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding-bottom: 60px;
      transition: background 0.2s, color 0.2s;
    }

    /* Barra de Ferramentas Superior */
    .toolbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--paper);
      border-bottom: 1px solid var(--border);
      padding: 12px 20px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 2px 10px rgba(0,0,0,0.04);
    }

    .toolbar-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .brand {
      font-weight: 800;
      font-size: 0.95rem;
      color: var(--primary);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .status-badge {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.75rem;
      padding: 3px 8px;
      border-radius: 999px;
      background: var(--accent);
      color: var(--primary);
    }

    button, .btn {
      font-family: inherit;
      font-size: 0.85rem;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--paper);
      color: var(--text);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.15s ease;
    }

    button:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    button.primary {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    button.primary:hover {
      background: var(--primary-hover);
      color: #fff;
    }

    button.danger:hover {
      border-color: var(--danger);
      color: var(--danger);
    }

    /* Folha do Trabalho */
    .paper {
      max-width: 920px;
      margin: 30px auto;
      background: var(--paper);
      border: 1px solid var(--border);
      border-radius: 16px;
      box-shadow: var(--shadow);
      padding: 48px;
    }

    [contenteditable="true"] {
      outline: none;
      border-radius: 6px;
      transition: background 0.15s, box-shadow 0.15s;
    }

    body:not(.presentation) [contenteditable="true"]:hover {
      background: rgba(37, 99, 235, 0.05);
    }

    body:not(.presentation) [contenteditable="true"]:focus {
      background: rgba(37, 99, 235, 0.08);
      box-shadow: 0 0 0 2px var(--primary);
      padding: 2px 6px;
    }

    /* Cabeçalho Acadêmico */
    .doc-header {
      text-align: center;
      border-bottom: 2px solid var(--border);
      padding-bottom: 28px;
      margin-bottom: 32px;
    }

    .institution {
      font-size: 0.9rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--primary);
      margin-bottom: 8px;
    }

    .doc-title {
      font-size: 2.1rem;
      font-weight: 800;
      line-height: 1.2;
      margin-bottom: 10px;
    }

    .doc-subtitle {
      font-size: 1.05rem;
      color: var(--muted);
      max-width: 680px;
      margin: 0 auto 20px;
    }

    .meta-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
      text-align: left;
      background: var(--accent);
      padding: 14px 18px;
      border-radius: 10px;
      font-size: 0.88rem;
    }

    .meta-item strong {
      display: block;
      font-size: 0.72rem;
      text-transform: uppercase;
      color: var(--muted);
      letter-spacing: 0.04em;
    }

    /* Seções */
    .section-block {
      position: relative;
      margin-bottom: 36px;
      padding: 16px;
      border: 1px solid transparent;
      border-radius: 12px;
    }

    body:not(.presentation) .section-block:hover {
      border-color: var(--border);
    }

    .section-controls {
      display: flex;
      justify-content: flex-end;
      gap: 6px;
      margin-bottom: 8px;
    }

    .section-controls button {
      padding: 4px 8px;
      font-size: 0.75rem;
    }

    .section-title {
      font-size: 1.35rem;
      font-weight: 700;
      margin-bottom: 10px;
      color: var(--text);
      border-left: 4px solid var(--primary);
      padding-left: 12px;
    }

    .section-text {
      color: var(--text);
      font-size: 0.98rem;
      white-space: pre-line;
    }

    /* Grade de Produtos */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 18px;
      margin-top: 16px;
    }

    .product-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      background: var(--paper);
      display: flex;
      flex-direction: column;
      transition: transform 0.15s;
    }

    .product-img-wrap {
      position: relative;
      width: 100%;
      height: 180px;
      background: var(--accent);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      cursor: pointer;
    }

    .product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .img-overlay {
      position: absolute;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      color: #fff;
      font-size: 0.8rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      transition: opacity 0.2s;
    }

    .product-img-wrap:hover .img-overlay {
      opacity: 1;
    }

    .product-body {
      padding: 14px;
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .product-tag {
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--primary);
      background: var(--accent);
      padding: 2px 8px;
      border-radius: 6px;
      align-self: flex-start;
    }

    .product-name {
      font-size: 1.05rem;
      font-weight: 700;
    }

    .product-price {
      font-family: 'JetBrains Mono', monospace;
      font-size: 0.9rem;
      font-weight: 600;
      color: #16a34a;
    }

    .product-desc {
      font-size: 0.88rem;
      color: var(--muted);
      flex: 1;
    }

    .product-footer {
      padding: 8px 14px;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Barra para adicionar novas seções */
    .add-bar {
      margin-top: 24px;
      padding: 18px;
      border: 2px dashed var(--border);
      border-radius: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      align-items: center;
    }

    /* Modal de Produto */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.6);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 200;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      background: var(--paper);
      border: 1px solid var(--border);
      border-radius: 14px;
      max-width: 460px;
      width: 100%;
      padding: 24px;
      box-shadow: var(--shadow);
    }

    .modal h3 {
      margin-bottom: 14px;
      font-size: 1.2rem;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .form-group input, .form-group textarea {
      width: 100%;
      padding: 9px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--paper);
      color: var(--text);
      font-family: inherit;
      font-size: 0.9rem;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 16px;
    }

    /* Modo Apresentação e Impressão */
    body.presentation .edit-only {
      display: none !important;
    }

    body.presentation .paper {
      margin-top: 20px;
    }

    @media print {
      body {
        background: #fff;
        color: #000;
        padding: 0;
      }
      .toolbar, .edit-only {
        display: none !important;
      }
      .paper {
        box-shadow: none;
        border: none;
        margin: 0;
        padding: 10px;
        max-width: 100%;
      }
    }

    @media (max-width: 640px) {
      .paper {
        margin: 12px;
        padding: 22px;
      }
      .doc-title {
        font-size: 1.55rem;
      }
    }
  </style>
</head>
<body>

  <!-- Barra Superior -->
  <header class="toolbar">
    <div class="toolbar-group">
      <span class="brand">📘 Trabalho Escolar</span>
      <span class="status-badge" id="saveStatus">Salvo localmente</span>
    </div>
    <div class="toolbar-group">
      <button class="primary edit-only" onclick="openProductModal()">+ Adicionar Produto</button>
      <button onclick="togglePresentation()" id="btnPresentation">👁️ Apresentação</button>
      <button onclick="toggleTheme()">🌓 Tema</button>
      <button onclick="exportJSON()" class="edit-only">💾 Baixar Backup</button>
      <button onclick="document.getElementById('importFile').click()" class="edit-only">📂 Importar</button>
      <input type="file" id="importFile" accept=".json" style="display:none" onchange="importJSON(event)" />
      <button onclick="window.print()">🖨️ PDF / Imprimir</button>
      <button class="danger edit-only" onclick="resetData()">↺ Resetar</button>
    </div>
  </header>

  <!-- Folha Principal -->
  <main class="paper" id="paper">
    <div class="doc-header">
      <div class="institution" contenteditable="true" data-field="institution">Escola Secundária / Instituto Técnico</div>
      <h1 class="doc-title" contenteditable="true" data-field="title">Projeto de Empreendedorismo e Catálogo de Produtos</h1>
      <p class="doc-subtitle" contenteditable="true" data-field="subtitle">Clique em qualquer texto para editar livremente. Adicione fotos e descrições dos produtos do grupo.</p>

      <div class="meta-grid">
        <div class="meta-item">
          <strong>Integrantes do Grupo</strong>
          <span contenteditable="true" data-field="authors">João Silva, Maria Santos, Carlos Lima</span>
        </div>
        <div class="meta-item">
          <strong>Disciplina</strong>
          <span contenteditable="true" data-field="subject">Gestão e Empreendedorismo</span>
        </div>
        <div class="meta-item">
          <strong>Professor(a)</strong>
          <span contenteditable="true" data-field="teacher">Prof. Ana Oliveira</span>
        </div>
        <div class="meta-item">
          <strong>Turma / Data</strong>
          <span contenteditable="true" data-field="date">12ª Classe • Dezembro 2026</span>
        </div>
      </div>
    </div>

    <!-- Container Dinâmico de Seções -->
    <div id="sectionsContainer"></div>

    <!-- Adicionar Novas Seções -->
    <div class="add-bar edit-only">
      <span style="font-size:0.85rem; color:var(--muted); font-weight:600;">Adicionar bloco ao trabalho:</span>
      <button onclick="addSection('text')">+ Seção de Texto</button>
      <button onclick="addSection('products')">+ Catálogo de Produtos</button>
    </div>
  </main>

  <!-- Modal para Adicionar Produto -->
  <div class="modal-backdrop" id="productModal">
    <div class="modal">
      <h3>Novo Produto</h3>
      <div class="form-group">
        <label>Nome do Produto</label>
        <input type="text" id="prodName" placeholder="Ex: Kit Solar Portátil" />
      </div>
      <div class="form-group">
        <label>Categoria</label>
        <input type="text" id="prodCategory" placeholder="Ex: Tecnologia / Sustentabilidade" />
      </div>
      <div class="form-group">
        <label>Preço / Valor</label>
        <input type="text" id="prodPrice" placeholder="Ex: 15.000 Kz" />
      </div>
      <div class="form-group">
        <label>Imagem (Escolher ficheiro do dispositivo)</label>
        <input type="file" id="prodFile" accept="image/*" />
      </div>
      <div class="form-group">
        <label>Ou cole o link (URL) da imagem</label>
        <input type="url" id="prodUrl" placeholder="https://exemplo.com/imagem.jpg" />
      </div>
      <div class="form-group">
        <label>Descrição do Produto</label>
        <textarea id="prodDesc" rows="3" placeholder="Explique as características e benefícios do produto..."></textarea>
      </div>
      <div class="modal-actions">
        <button onclick="closeProductModal()">Cancelar</button>
        <button class="primary" onclick="saveNewProduct()">Salvar Produto</button>
      </div>
    </div>
  </div>

  <!-- Input oculto para trocar foto de produto existente -->
  <input type="file" id="replacePhotoInput" accept="image/*" style="display:none" />

  <script>
    const STORAGE_KEY = 'trabalho_escolar_v1';

    const defaultData = {
      institution: 'Escola Secundária / Instituto Técnico',
      title: 'Projeto de Empreendedorismo e Catálogo de Produtos',
      subtitle: 'Clique em qualquer texto para editar livremente. Adicione fotos e descrições dos produtos do grupo.',
      authors: 'João Silva, Maria Santos, Carlos Lima',
      subject: 'Gestão e Empreendedorismo',
      teacher: 'Prof. Ana Oliveira',
      date: '12ª Classe • Dezembro 2026',
      sections: [
        {
          id: 'sec_1',
          type: 'text',
          title: '1. Introdução e Objetivo',
          content: 'Este trabalho apresenta o desenvolvimento de uma linha de produtos focada em inovação, acessibilidade e impacto positivo na comunidade. Cada item abaixo foi pesquisado e estruturado pelo grupo.'
        },
        {
          id: 'sec_2',
          type: 'products',
          title: '2. Catálogo de Produtos Apresentados',
          products: [
            {
              id: 'p_1',
              name: 'Produto Exemplo 1',
              category: 'Categoria A',
              price: '5.000 Kz',
              desc: 'Clique neste texto para editar a descrição ou clique na imagem acima para enviar uma foto do seu computador ou telemóvel.',
              image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=600&q=80'
            },
            {
              id: 'p_2',
              name: 'Produto Exemplo 2',
              category: 'Categoria B',
              price: '12.500 Kz',
              desc: 'Você pode adicionar quantos produtos quiser usando o botão "+ Adicionar Produto" no topo da página.',
              image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=600&q=80'
            }
          ]
        },
        {
          id: 'sec_3',
          type: 'text',
          title: '3. Conclusão',
          content: 'Concluímos que a organização visual e a clareza na apresentação dos produtos facilitam a compreensão da proposta de valor do projeto.'
        }
      ]
    };

    let state = loadState();
    let replacingTarget = null;

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        return saved ? JSON.parse(saved) : structuredClone(defaultData);
      } catch {
        return structuredClone(defaultData);
      }
    }

    function persist() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      const badge = document.getElementById('saveStatus');
      badge.textContent = 'Salvo agora ✓';
      clearTimeout(window._saveTimer);
      window._saveTimer = setTimeout(() => {
        badge.textContent = 'Salvo localmente';
      }, 1500);
    }

    function render() {
      // Cabeçalho
      document.querySelectorAll('[data-field]').forEach(el => {
        const key = el.getAttribute('data-field');
        if (state[key] !== undefined) el.textContent = state[key];
      });

      const container = document.getElementById('sectionsContainer');
      container.innerHTML = '';

      state.sections.forEach((sec, idx) => {
        const secEl = document.createElement('section');
        secEl.className = 'section-block';

        let inner = `
          <div class="section-controls edit-only">
            <button onclick="moveSection(${idx}, -1)" title="Subir">↑</button>
            <button onclick="moveSection(${idx}, 1)" title="Descer">↓</button>
            <button class="danger" onclick="deleteSection(${idx})">Remover seção</button>
          </div>
          <h2 class="section-title" contenteditable="true" onblur="updateSectionTitle(${idx}, this.textContent)">${escapeHtml(sec.title)}</h2>
        `;

        if (sec.type === 'text') {
          inner += `<div class="section-text" contenteditable="true" onblur="updateSectionContent(${idx}, this.innerText)">${escapeHtml(sec.content)}</div>`;
        } else if (sec.type === 'products') {
          inner += `<div class="products-grid">`;
          sec.products.forEach((prod, pIdx) => {
            inner += `
              <article class="product-card">
                <div class="product-img-wrap" onclick="triggerReplacePhoto(${idx}, ${pIdx})">
                  <img src="${prod.image}" alt="${escapeHtml(prod.name)}" />
                  <div class="img-overlay edit-only">📷 Alterar Imagem</div>
                </div>
                <div class="product-body">
                  <span class="product-tag" contenteditable="true" onblur="updateProduct(${idx}, ${pIdx}, 'category', this.textContent)">${escapeHtml(prod.category)}</span>
                  <h3 class="product-name" contenteditable="true" onblur="updateProduct(${idx}, ${pIdx}, 'name', this.textContent)">${escapeHtml(prod.name)}</h3>
                  <div class="product-price" contenteditable="true" onblur="updateProduct(${idx}, ${pIdx}, 'price', this.textContent)">${escapeHtml(prod.price)}</div>
                  <p class="product-desc" contenteditable="true" onblur="updateProduct(${idx}, ${pIdx}, 'desc', this.innerText)">${escapeHtml(prod.desc)}</p>
                </div>
                <div class="product-footer edit-only">
                  <button style="padding:4px 8px; font-size:0.75rem;" onclick="triggerReplacePhoto(${idx}, ${pIdx})">Trocar foto</button>
                  <button class="danger" style="padding:4px 8px; font-size:0.75rem;" onclick="deleteProduct(${idx}, ${pIdx})">Excluir</button>
                </div>
              </article>
            `;
          });
          inner += `</div>`;
        }

        secEl.innerHTML = inner;
        container.appendChild(secEl);
      });
    }

    // Sincronizar cabeçalho
    document.querySelectorAll('[data-field]').forEach(el => {
      el.addEventListener('blur', () => {
        state[el.getAttribute('data-field')] = el.textContent;
        persist();
      });
    });

    function updateSectionTitle(idx, val) {
      state.sections[idx].title = val;
      persist();
    }

    function updateSectionContent(idx, val) {
      state.sections[idx].content = val;
      persist();
    }

    function updateProduct(secIdx, prodIdx, field, val) {
      state.sections[secIdx].products[prodIdx][field] = val;
      persist();
    }

    function addSection(type) {
      const num = state.sections.length + 1;
      if (type === 'text') {
        state.sections.push({
          id: 'sec_' + Date.now(),
          type: 'text',
          title: `${num}. Nova Seção de Texto`,
          content: 'Escreva aqui o conteúdo desta seção...'
        });
      } else {
        state.sections.push({
          id: 'sec_' + Date.now(),
          type: 'products',
          title: `${num}. Novos Produtos`,
          products: []
        });
      }
      persist();
      render();
    }

    function moveSection(idx, dir) {
      const target = idx + dir;
      if (target < 0 || target >= state.sections.length) return;
      const [item] = state.sections.splice(idx, 1);
      state.sections.splice(target, 0, item);
      persist();
      render();
    }

    function deleteSection(idx) {
      if (!confirm('Remover esta seção inteira?')) return;
      state.sections.splice(idx, 1);
      persist();
      render();
    }

    function deleteProduct(secIdx, prodIdx) {
      if (!confirm('Excluir este produto?')) return;
      state.sections[secIdx].products.splice(prodIdx, 1);
      persist();
      render();
    }

    // Modal Novo Produto
    function openProductModal() {
      document.getElementById('productModal').classList.add('open');
    }

    function closeProductModal() {
      document.getElementById('productModal').classList.remove('open');
      document.getElementById('prodName').value = '';
      document.getElementById('prodCategory').value = '';
      document.getElementById('prodPrice').value = '';
      document.getElementById('prodFile').value = '';
      document.getElementById('prodUrl').value = '';
      document.getElementById('prodDesc').value = '';
    }

    function saveNewProduct() {
      const name = document.getElementById('prodName').value.trim() || 'Novo Produto';
      const category = document.getElementById('prodCategory').value.trim() || 'Geral';
      const price = document.getElementById('prodPrice').value.trim() || 'Sob consulta';
      const desc = document.getElementById('prodDesc').value.trim() || 'Descrição do produto.';
      const fileInput = document.getElementById('prodFile');
      const urlInput = document.getElementById('prodUrl').value.trim();

      const insertProduct = (imgSrc) => {
        let prodSection = state.sections.find(s => s.type === 'products');
        if (!prodSection) {
          prodSection = {
            id: 'sec_' + Date.now(),
            type: 'products',
            title: 'Catálogo de Produtos',
            products: []
          };
          state.sections.push(prodSection);
        }
        prodSection.products.push({
          id: 'p_' + Date.now(),
          name,
          category,
          price,
          desc,
          image: imgSrc
        });
        persist();
        render();
        closeProductModal();
      };

      if (fileInput.files && fileInput.files[0]) {
        const reader = new FileReader();
        reader.onload = (e) => insertProduct(e.target.result);
        reader.readAsDataURL(fileInput.files[0]);
      } else if (urlInput) {
        insertProduct(urlInput);
      } else {
        insertProduct('https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?auto=format&fit=crop&w=600&q=80');
      }
    }

    // Trocar foto existente
    function triggerReplacePhoto(secIdx, prodIdx) {
      if (document.body.classList.contains('presentation')) return;
      replacingTarget = { secIdx, prodIdx };
      document.getElementById('replacePhotoInput').click();
    }

    document.getElementById('replacePhotoInput').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file || !replacingTarget) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        const { secIdx, prodIdx } = replacingTarget;
        state.sections[secIdx].products[prodIdx].image = ev.target.result;
        persist();
        render();
        e.target.value = '';
      };
      reader.readAsDataURL(file);
    });

    // Apresentação e Tema
    function togglePresentation() {
      const active = document.body.classList.toggle('presentation');
      document.getElementById('btnPresentation').textContent = active ? '✏️ Voltar a Editar' : '👁️ Apresentação';
    }

    function toggleTheme() {
      document.body.classList.toggle('dark');
    }

    // Exportar / Importar / Resetar
    function exportJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'trabalho-escolar-backup.json';
      a.click();
    }

    function importJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          state = JSON.parse(e.target.result);
          persist();
          render();
          alert('Backup carregado com sucesso!');
        } catch {
          alert('Ficheiro inválido.');
        }
      };
      reader.readAsText(file);
    }

    function resetData() {
      if (!confirm('Restaurar o modelo original? Todas as alterações atuais serão apagadas.')) return;
      state = structuredClone(defaultData);
      persist();
      render();
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;');
    }

    render();
  </script>
</body>
</html>
