<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Discord Vault — Painel de Entrega Automática</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* ==========================================================================
           1. DESIGN TOKENS & VARIÁVEIS DE TEMA (PREMIUM DARK / DISCORD BLURPLE)
           ========================================================================== */
        :root {
            --bg-primary: #0b0d14;
            --bg-secondary: #10131e;
            --bg-card: #131622;
            --bg-card-elevated: #181c2b;
            --bg-input: #0a0c12;
            --border-subtle: rgba(255, 255, 255, 0.08);
            --border-strong: rgba(255, 255, 255, 0.15);
            --discord-blurple: #5865F2;
            --discord-hover: #4752C4;
            --accent-purple: #7c3aed;
            --accent-sky: #38bdf8;
            --accent-emerald: #10b981;
            --accent-amber: #f59e0b;
            --accent-red: #ef4444;
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --text-muted: #64748b;
            --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
            --radius-sm: 10px;
            --radius-md: 14px;
            --radius-lg: 20px;
            --radius-xl: 26px;
            --shadow-card: 0 24px 60px -15px rgba(0, 0, 0, 0.7), 0 0 0 1px rgba(255, 255, 255, 0.05);
            --shadow-glow: 0 10px 30px -5px rgba(88, 101, 242, 0.35);
            --transition: all 0.22s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* ==========================================================================
           2. RESET & BASE STYLES
           ========================================================================== */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-sans);
            background-color: var(--bg-primary);
            color: var(--text-primary);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            line-height: 1.55;
            overflow-x: hidden;
            background-image:
                radial-gradient(circle at 15% 10%, rgba(88, 101, 242, 0.14) 0%, transparent 40%),
                radial-gradient(circle at 85% 85%, rgba(124, 58, 237, 0.12) 0%, transparent 45%),
                linear-gradient(180deg, #0b0d14 0%, #090b11 100%);
        }

        button, input, select, textarea {
            font-family: inherit;
            color: inherit;
        }

        button {
            cursor: pointer;
            border: none;
            background: none;
        }

        a {
            color: inherit;
            text-decoration: none;
        }

        .hidden {
            display: none !important;
        }

        /* ==========================================================================
           3. CABEÇALHO & LAYOUT PRINCIPAL
           ========================================================================== */
        .topbar {
            width: 100%;
            border-bottom: 1px solid var(--border-subtle);
            background: rgba(11, 13, 20, 0.82);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            position: sticky;
            top: 0;
            z-index: 40;
        }

        .topbar-inner {
            max-width: 1180px;
            margin: 0 auto;
            padding: 0.9rem 1.25rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            cursor: pointer;
        }

        .brand-logo {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            background: linear-gradient(135deg, var(--discord-blurple), var(--accent-purple));
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 6px 20px rgba(88, 101, 242, 0.35);
            flex-shrink: 0;
        }

        .brand-title {
            font-weight: 800;
            font-size: 1.05rem;
            letter-spacing: -0.02em;
            color: #fff;
        }

        .brand-subtitle {
            font-size: 0.72rem;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            gap: 0.35rem;
        }

        .status-dot {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: var(--accent-emerald);
            box-shadow: 0 0 8px var(--accent-emerald);
            display: inline-block;
        }

        .topbar-actions {
            display: flex;
            align-items: center;
            gap: 0.65rem;
        }

        .btn-ghost {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            padding: 0.55rem 0.95rem;
            border-radius: var(--radius-sm);
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border-subtle);
            color: var(--text-secondary);
            font-size: 0.82rem;
            font-weight: 600;
            transition: var(--transition);
        }

        .btn-ghost:hover {
            background: rgba(255, 255, 255, 0.09);
            border-color: var(--border-strong);
            color: #fff;
        }

        .main-wrapper {
            flex: 1;
            width: 100%;
            max-width: 1180px;
            margin: 0 auto;
            padding: 2rem 1.25rem 3.5rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        /* ==========================================================================
           4. CARDS & ANIMAÇÕES
           ========================================================================== */
        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(14px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .animate-in {
            animation: fadeSlideUp 0.36s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .card {
            width: 100%;
            background: linear-gradient(180deg, rgba(22, 26, 40, 0.94) 0%, rgba(16, 19, 30, 0.98) 100%);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-xl);
            box-shadow: var(--shadow-card);
            position: relative;
            overflow: hidden;
        }

        .card-accent-top::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, var(--discord-blurple), var(--accent-purple), var(--accent-sky));
        }

        /* ==========================================================================
           5. TELA INICIAL — ACESSO DO CLIENTE
           ========================================================================== */
        .client-box {
            max-width: 520px;
            padding: 2.25rem 2rem;
        }

        .hero-header {
            text-align: center;
            margin-bottom: 1.75rem;
        }

        .hero-icon-wrap {
            width: 68px;
            height: 68px;
            margin: 0 auto 1.15rem;
            border-radius: 20px;
            background: linear-gradient(135deg, rgba(88, 101, 242, 0.22), rgba(124, 58, 237, 0.22));
            border: 1px solid rgba(88, 101, 242, 0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 12px 30px rgba(88, 101, 242, 0.22);
        }

        .hero-title {
            font-size: 1.85rem;
            font-weight: 800;
            letter-spacing: -0.025em;
            color: #fff;
            margin-bottom: 0.4rem;
        }

        .hero-subtitle {
            font-size: 0.95rem;
            color: var(--text-secondary);
        }

        /* Seletor de Quantidade (1 a 4) */
        .qty-section {
            margin-bottom: 1.4rem;
        }

        .qty-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.5rem;
            margin-bottom: 0.55rem;
        }

        .field-label {
            font-size: 0.74rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.06em;
            color: var(--text-secondary);
        }

        .qty-badge {
            font-size: 0.72rem;
            font-weight: 600;
            color: var(--accent-sky);
            background: rgba(56, 189, 248, 0.1);
            border: 1px solid rgba(56, 189, 248, 0.25);
            padding: 0.2rem 0.6rem;
            border-radius: 999px;
        }

        .qty-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0.45rem;
            background: var(--bg-input);
            padding: 0.35rem;
            border-radius: var(--radius-md);
            border: 1px solid var(--border-subtle);
        }

        .qty-btn {
            padding: 0.6rem 0.4rem;
            border-radius: var(--radius-sm);
            font-size: 0.82rem;
            font-weight: 600;
            color: var(--text-secondary);
            transition: var(--transition);
            text-align: center;
        }

        .qty-btn:hover {
            color: #fff;
            background: rgba(255, 255, 255, 0.05);
        }

        .qty-btn.active {
            background: linear-gradient(135deg, var(--discord-blurple), var(--accent-purple));
            color: #fff;
            font-weight: 700;
            box-shadow: 0 4px 14px rgba(88, 101, 242, 0.35);
        }

        /* Inputs de Código */
        .inputs-stack {
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
            margin-bottom: 1.25rem;
        }

        .input-group label {
            display: block;
            margin-bottom: 0.4rem;
        }

        .input-wrap {
            position: relative;
            display: flex;
            align-items: center;
        }

        .input-icon {
            position: absolute;
            left: 0.95rem;
            color: var(--text-muted);
            display: flex;
            align-items: center;
            pointer-events: none;
        }

        .code-input {
            width: 100%;
            padding: 0.88rem 1rem 0.88rem 2.75rem;
            background: var(--bg-input);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-md);
            font-family: var(--font-mono);
            font-size: 1rem;
            font-weight: 600;
            letter-spacing: 0.06em;
            color: #fff;
            transition: var(--transition);
        }

        .code-input::placeholder {
            color: var(--text-muted);
            font-weight: 400;
        }

        .code-input:focus {
            outline: none;
            border-color: var(--discord-blurple);
            box-shadow: 0 0 0 3px rgba(88, 101, 242, 0.25);
        }

        .code-input.input-error {
            border-color: var(--accent-red);
            box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.22);
        }

        .code-input.input-duplicate {
            border-color: var(--accent-amber);
            box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.22);
        }

        /* Caixa de Alerta / Validação Didática */
        .alert-box {
            border-radius: var(--radius-md);
            padding: 0.9rem 1rem;
            margin-bottom: 1.15rem;
            display: flex;
            align-items: flex-start;
            gap: 0.7rem;
            font-size: 0.85rem;
            line-height: 1.5;
        }

        .alert-error {
            background: rgba(239, 68, 68, 0.12);
            border: 1px solid rgba(239, 68, 68, 0.35);
            color: #fecaca;
        }

        .alert-duplicate {
            background: rgba(245, 158, 11, 0.12);
            border: 1px solid rgba(245, 158, 11, 0.38);
            color: #fde68a;
        }

        .btn-quick-switch {
            margin-top: 0.6rem;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            padding: 0.42rem 0.8rem;
            border-radius: 8px;
            background: rgba(245, 158, 11, 0.2);
            border: 1px solid rgba(245, 158, 11, 0.45);
            color: #fef3c7;
            font-size: 0.78rem;
            font-weight: 700;
            transition: var(--transition);
        }

        .btn-quick-switch:hover {
            background: rgba(245, 158, 11, 0.32);
        }

        /* Botão Principal */
        .btn-primary {
            width: 100%;
            padding: 0.95rem 1.25rem;
            border-radius: var(--radius-md);
            background: linear-gradient(135deg, var(--discord-blurple), var(--accent-purple));
            color: #fff;
            font-size: 0.92rem;
            font-weight: 800;
            letter-spacing: 0.03em;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.55rem;
            box-shadow: var(--shadow-glow);
            transition: var(--transition);
        }

        .btn-primary:hover:not(:disabled) {
            transform: translateY(-1px);
            filter: brightness(1.08);
            box-shadow: 0 14px 34px -5px rgba(88, 101, 242, 0.5);
        }

        .btn-primary:active:not(:disabled) {
            transform: scale(0.985);
        }

        .btn-primary:disabled {
            opacity: 0.65;
            cursor: not-allowed;
        }

        /* Barra de Progresso Animada */
        .progress-panel {
            margin-top: 1.4rem;
            padding-top: 1.25rem;
            border-top: 1px solid var(--border-subtle);
        }

        .progress-info {
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-size: 0.8rem;
            margin-bottom: 0.55rem;
            gap: 0.5rem;
        }

        .progress-step-label {
            color: #c7d2fe;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .progress-pct {
            font-family: var(--font-mono);
            font-weight: 700;
            color: #fff;
        }

        .progress-track {
            width: 100%;
            height: 9px;
            background: var(--bg-input);
            border-radius: 999px;
            overflow: hidden;
            border: 1px solid var(--border-subtle);
        }

        .progress-bar {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, var(--discord-blurple), var(--accent-purple), var(--accent-sky));
            border-radius: 999px;
            transition: width 0.32s ease;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .spinner {
            animation: spin 0.9s linear infinite;
        }

        .security-footer {
            margin-top: 1.65rem;
            padding-top: 1.2rem;
            border-top: 1px solid var(--border-subtle);
            text-align: center;
        }

        .security-line {
            font-size: 0.78rem;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.4rem;
            font-weight: 500;
        }

        .security-hint {
            font-size: 0.72rem;
            color: var(--text-muted);
            margin-top: 0.35rem;
        }

        .security-hint code {
            font-family: var(--font-mono);
            color: var(--text-secondary);
            background: rgba(255, 255, 255, 0.05);
            padding: 0.1rem 0.35rem;
            border-radius: 5px;
        }

        /* ==========================================================================
           6. ÁREA INTERNA — DADOS DA(S) CONTA(S) & TUTORIAL
           ========================================================================== */
        .account-view-container {
            width: 100%;
            max-width: 720px;
            display: flex;
            flex-direction: column;
            gap: 1.35rem;
        }

        .account-topbar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 0.75rem;
        }

        .delivery-summary-badge {
            font-size: 0.78rem;
            font-weight: 700;
            color: #6ee7b7;
            background: rgba(16, 185, 129, 0.12);
            border: 1px solid rgba(16, 185, 129, 0.3);
            padding: 0.42rem 0.85rem;
            border-radius: 999px;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }

        .account-card {
            padding: 1.75rem;
        }

        .account-card-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
            padding-bottom: 1.25rem;
            border-bottom: 1px solid var(--border-subtle);
        }

        .account-card-identity {
            display: flex;
            align-items: center;
            gap: 0.9rem;
        }

        .discord-badge-icon {
            width: 52px;
            height: 52px;
            border-radius: 16px;
            background: linear-gradient(135deg, var(--discord-blurple), var(--accent-purple));
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 8px 24px rgba(88, 101, 242, 0.35);
            flex-shrink: 0;
        }

        .account-card-title {
            font-size: 1.25rem;
            font-weight: 800;
            letter-spacing: -0.015em;
            color: #fff;
        }

        .account-card-product {
            font-size: 0.84rem;
            color: var(--text-secondary);
            margin-top: 0.15rem;
        }

        .account-badges {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.5rem;
        }

        .code-pill {
            font-family: var(--font-mono);
            font-size: 0.76rem;
            font-weight: 600;
            color: #cbd5e1;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--border-subtle);
            padding: 0.32rem 0.7rem;
            border-radius: 999px;
        }

        .status-pill-active {
            font-size: 0.76rem;
            font-weight: 700;
            color: #34d399;
            background: rgba(16, 185, 129, 0.14);
            border: 1px solid rgba(16, 185, 129, 0.32);
            padding: 0.32rem 0.75rem;
            border-radius: 999px;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }

        .cred-fields {
            margin-top: 1.35rem;
            display: flex;
            flex-direction: column;
            gap: 1.1rem;
        }

        .cred-row {
            display: flex;
            flex-direction: column;
            gap: 0.45rem;
        }

        .cred-control {
            display: flex;
            gap: 0.6rem;
        }

        .cred-value-box {
            flex: 1;
            min-width: 0;
            background: var(--bg-input);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-md);
            padding: 0.82rem 1rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.65rem;
        }

        .cred-value-left {
            display: flex;
            align-items: center;
            gap: 0.65rem;
            min-width: 0;
        }

        .cred-text {
            font-family: var(--font-mono);
            font-size: 0.95rem;
            font-weight: 600;
            color: #fff;
            word-break: break-all;
            user-select: all;
        }

        .btn-icon-toggle {
            padding: 0.38rem;
            border-radius: 8px;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
            flex-shrink: 0;
        }

        .btn-icon-toggle:hover {
            background: rgba(255, 255, 255, 0.08);
            color: #fff;
        }

        .btn-copy {
            padding: 0.82rem 1.1rem;
            border-radius: var(--radius-md);
            background: rgba(88, 101, 242, 0.16);
            border: 1px solid rgba(88, 101, 242, 0.35);
            color: #c7d2fe;
            font-size: 0.84rem;
            font-weight: 700;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            white-space: nowrap;
            transition: var(--transition);
            flex-shrink: 0;
        }

        .btn-copy:hover {
            background: rgba(88, 101, 242, 0.28);
            color: #fff;
        }

        .btn-copy.copied {
            background: rgba(16, 185, 129, 0.2);
            border-color: rgba(16, 185, 129, 0.45);
            color: #6ee7b7;
        }

        /* Tutorial Card */
        .tutorial-card {
            padding: 1.75rem;
        }

        .tutorial-header {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            padding-bottom: 1.1rem;
            border-bottom: 1px solid var(--border-subtle);
            margin-bottom: 1.25rem;
        }

        .tutorial-icon-box {
            width: 42px;
            height: 42px;
            border-radius: 12px;
            background: rgba(56, 189, 248, 0.14);
            border: 1px solid rgba(56, 189, 248, 0.3);
            color: var(--accent-sky);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .tutorial-title {
            font-size: 1.05rem;
            font-weight: 800;
            color: #fff;
            letter-spacing: -0.01em;
        }

        .tutorial-intro {
            font-size: 1rem;
            font-weight: 700;
            color: #fff;
            margin-bottom: 0.35rem;
        }

        .tutorial-sub {
            font-size: 0.9rem;
            color: var(--text-secondary);
            margin-bottom: 1.1rem;
        }

        .steps-list {
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
        }

        .step-item {
            background: rgba(10, 12, 18, 0.78);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-md);
            padding: 0.95rem 1.05rem;
            font-size: 0.9rem;
            color: #e2e8f0;
        }

        .step-title {
            font-weight: 600;
            color: #fff;
            margin-bottom: 0.35rem;
        }

        .external-link {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            color: var(--accent-sky);
            font-weight: 700;
            text-decoration: underline;
            text-underline-offset: 4px;
            word-break: break-all;
        }

        .external-link:hover {
            color: #7dd3fc;
        }

        .tut-example-box {
            margin-top: 0.55rem;
            padding-left: 0.85rem;
            border-left: 2px solid var(--discord-blurple);
            display: flex;
            flex-direction: column;
            gap: 0.3rem;
            font-size: 0.85rem;
            color: var(--text-secondary);
        }

        .tut-highlight {
            font-family: var(--font-mono);
            font-weight: 700;
            color: #a5b4fc;
        }

        .mini-copy-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.3rem;
            padding: 0.2rem 0.55rem;
            border-radius: 6px;
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid var(--border-subtle);
            color: #cbd5e1;
            font-size: 0.72rem;
            font-weight: 600;
            margin-left: 0.4rem;
            transition: var(--transition);
        }

        .mini-copy-btn:hover {
            background: rgba(255, 255, 255, 0.12);
            color: #fff;
        }

        .tut-table-wrap {
            margin-top: 0.6rem;
            overflow-x: auto;
            border-radius: var(--radius-sm);
            border: 1px solid var(--border-subtle);
        }

        .tut-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.82rem;
            text-align: left;
        }

        .tut-table th {
            padding: 0.55rem 0.75rem;
            background: rgba(255, 255, 255, 0.03);
            color: var(--text-secondary);
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            border-bottom: 1px solid var(--border-subtle);
        }

        .tut-table td {
            padding: 0.55rem 0.75rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.04);
        }

        .tut-table tr:last-child td {
            border-bottom: none;
        }

        .tutorial-footer {
            margin-top: 1.2rem;
            padding-top: 1rem;
            border-top: 1px solid var(--border-subtle);
            display: flex;
            flex-direction: column;
            gap: 0.35rem;
            font-size: 0.88rem;
        }

        .tut-success {
            color: #34d399;
            font-weight: 700;
        }

        .tut-support {
            color: var(--text-secondary);
        }

        /* ==========================================================================
           7. PAINEL ADMINISTRATIVO
           ========================================================================== */
        .admin-container {
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .admin-header-bar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
        }

        .admin-title-group h2 {
            font-size: 1.5rem;
            font-weight: 800;
            color: #fff;
        }

        .admin-title-group p {
            font-size: 0.85rem;
            color: var(--text-secondary);
        }

        .admin-actions-top {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1rem;
        }

        .stat-card {
            background: var(--bg-card);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-lg);
            padding: 1.15rem 1.25rem;
        }

        .stat-label {
            font-size: 0.74rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--text-secondary);
        }

        .stat-value {
            font-size: 1.75rem;
            font-weight: 800;
            margin-top: 0.25rem;
            font-family: var(--font-mono);
        }

        .admin-form-card {
            padding: 1.5rem;
        }

        .admin-form-title {
            font-size: 1.05rem;
            font-weight: 800;
            margin-bottom: 1.1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .admin-form-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
        }

        .admin-field {
            display: flex;
            flex-direction: column;
            gap: 0.4rem;
        }

        .admin-input {
            width: 100%;
            padding: 0.75rem 0.9rem;
            background: var(--bg-input);
            border: 1px solid var(--border-subtle);
            border-radius: var(--radius-sm);
            font-size: 0.9rem;
            color: #fff;
            transition: var(--transition);
        }

        .admin-input:focus {
            outline: none;
            border-color: var(--discord-blurple);
        }

        .admin-code-row {
            display: flex;
            gap: 0.5rem;
        }

        .btn-generate {
            padding: 0 0.9rem;
            border-radius: var(--radius-sm);
            background: rgba(88, 101, 242, 0.18);
            border: 1px solid rgba(88, 101, 242, 0.35);
            color: #c7d2fe;
            font-size: 0.8rem;
            font-weight: 700;
            white-space: nowrap;
            transition: var(--transition);
        }

        .btn-generate:hover {
            background: rgba(88, 101, 242, 0.3);
            color: #fff;
        }

        .admin-form-footer {
            margin-top: 1.15rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
        }

        .checkbox-label {
            display: inline-flex;
            align-items: center;
            gap: 0.55rem;
            font-size: 0.85rem;
            color: var(--text-secondary);
            cursor: pointer;
            user-select: none;
        }

        .checkbox-label input[type="checkbox"] {
            width: 17px;
            height: 17px;
            accent-color: var(--discord-blurple);
            cursor: pointer;
        }

        .admin-list-card {
            padding: 1.5rem;
        }

        .admin-toolbar {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 0.85rem;
            margin-bottom: 1.15rem;
        }

        .search-box {
            flex: 1;
            min-width: 220px;
            max-width: 360px;
        }

        .filter-pills {
            display: flex;
            flex-wrap: wrap;
            gap: 0.4rem;
        }

        .filter-pill {
            padding: 0.45rem 0.85rem;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 600;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid var(--border-subtle);
            color: var(--text-secondary);
            transition: var(--transition);
        }

        .filter-pill.active {
            background: var(--discord-blurple);
            border-color: var(--discord-blurple);
            color: #fff;
        }

        .table-responsive {
            width: 100%;
            overflow-x: auto;
            border-radius: var(--radius-md);
            border: 1px solid var(--border-subtle);
        }

        .admin-table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 0.85rem;
        }

        .admin-table th {
            background: rgba(10, 12, 18, 0.85);
            padding: 0.85rem 1rem;
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--text-secondary);
            border-bottom: 1px solid var(--border-subtle);
            white-space: nowrap;
        }

        .admin-table td {
            padding: 0.85rem 1rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
            vertical-align: middle;
        }

        .admin-table tr:hover td {
            background: rgba(255, 255, 255, 0.02);
        }

        .admin-table tr:last-child td {
            border-bottom: none;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            padding: 0.25rem 0.65rem;
            border-radius: 999px;
            font-size: 0.72rem;
            font-weight: 700;
            white-space: nowrap;
        }

        .badge-available {
            background: rgba(16, 185, 129, 0.14);
            color: #34d399;
            border: 1px solid rgba(16, 185, 129, 0.3);
        }

        .badge-used {
            background: rgba(245, 158, 11, 0.14);
            color: #fbbf24;
            border: 1px solid rgba(245, 158, 11, 0.3);
        }

        .badge-single {
            background: rgba(124, 58, 237, 0.16);
            color: #c4b5fd;
            border: 1px solid rgba(124, 58, 237, 0.3);
        }

        .row-actions {
            display: flex;
            align-items: center;
            gap: 0.35rem;
        }

        .action-btn {
            padding: 0.42rem 0.6rem;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--border-subtle);
            color: var(--text-secondary);
            font-size: 0.75rem;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.3rem;
            transition: var(--transition);
            white-space: nowrap;
        }

        .action-btn:hover {
            background: rgba(255, 255, 255, 0.11);
            color: #fff;
        }

        .action-btn.danger:hover {
            background: rgba(239, 68, 68, 0.2);
            border-color: rgba(239, 68, 68, 0.4);
            color: #fca5a5;
        }

        /* ==========================================================================
           8. MODAIS & TOAST NOTIFICATION
           ========================================================================== */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(5, 7, 12, 0.8);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            z-index: 60;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
        }

        .modal-box {
            width: 100%;
            max-width: 440px;
            background: var(--bg-card-elevated);
            border: 1px solid var(--border-strong);
            border-radius: var(--radius-xl);
            padding: 1.75rem;
            box-shadow: var(--shadow-card);
        }

        .modal-title {
            font-size: 1.2rem;
            font-weight: 800;
            margin-bottom: 0.35rem;
        }

        .modal-desc {
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 1.2rem;
        }

        .modal-actions {
            margin-top: 1.25rem;
            display: flex;
            justify-content: flex-end;
            gap: 0.6rem;
        }

        .toast-container {
            position: fixed;
            bottom: 1.25rem;
            right: 1.25rem;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 0.55rem;
            max-width: calc(100vw - 2.5rem);
        }

        .toast {
            background: #1a1f30;
            border: 1px solid var(--border-strong);
            border-left: 4px solid var(--discord-blurple);
            color: #fff;
            padding: 0.8rem 1.05rem;
            border-radius: var(--radius-md);
            font-size: 0.84rem;
            font-weight: 600;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
            display: flex;
            align-items: center;
            gap: 0.6rem;
            animation: fadeSlideUp 0.25s ease forwards;
        }

        .toast.success { border-left-color: var(--accent-emerald); }
        .toast.error { border-left-color: var(--accent-red); }
        .toast.warning { border-left-color: var(--accent-amber); }

        .footer {
            text-align: center;
            padding: 1.25rem;
            font-size: 0.76rem;
            color: var(--text-muted);
            border-top: 1px solid var(--border-subtle);
        }

        /* ==========================================================================
           9. RESPONSIVIDADE (MOBILE & TABLET)
           ========================================================================== */
        @media (max-width: 768px) {
            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .admin-form-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 540px) {
            .client-box {
                padding: 1.65rem 1.25rem;
            }

            .hero-title {
                font-size: 1.55rem;
            }

            .qty-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .cred-control {
                flex-direction: column;
            }

            .btn-copy {
                width: 100%;
            }

            .account-card, .tutorial-card {
                padding: 1.35rem 1.15rem;
            }
        }
    </style>
</head>
<body>

    <!-- ======================================================================
         CABEÇALHO GLOBAL
         ====================================================================== -->
    <header class="topbar">
        <div class="topbar-inner">
            <div class="brand" onclick="App.goHome()" title="Voltar ao início">
                <div class="brand-logo">
                    <!-- Ícone Oficial Discord SVG -->
                    <svg width="24" height="24" viewBox="0 0 127.14 96.36" fill="#ffffff" aria-hidden="true">
                        <path d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.23,46,96.12,53,91.08,65.69,84.69,65.69Z"/>
                    </svg>
                </div>
                <div>
                    <div class="brand-title">Discord Vault</div>
                    <div class="brand-subtitle">
                        <span class="status-dot"></span>
                        Entrega Digital Automatizada
                    </div>
                </div>
            </div>

            <div class="topbar-actions">
                <button type="button" class="btn-ghost" onclick="App.openAdminGate()">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                    <span>Área Admin</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ======================================================================
         ÁREA PRINCIPAL
         ====================================================================== -->
    <main class="main-wrapper">

        <!-- ==================================================================
             VIEW 1: TELA INICIAL — ACESSO DO CLIENTE
             ================================================================== -->
        <section id="view-client" class="card card-accent-top client-box animate-in">
            <div class="hero-header">
                <div class="hero-icon-wrap">
                    <svg width="36" height="36" viewBox="0 0 127.14 96.36" fill="#818cf8" aria-hidden="true">
                        <path d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.23,46,96.12,53,91.08,65.69,84.69,65.69Z"/>
                    </svg>
                </div>
                <h1 class="hero-title">Bem-vindo!</h1>
                <p class="hero-subtitle">Obrigado por adquirir sua conta Discord de 30 dias.</p>
            </div>

            <!-- Seletor de Quantidade de Contas (1 a 4) -->
            <div class="qty-section">
                <div class="qty-header">
                    <span class="field-label">Quantas contas você adquiriu?</span>
                    <span id="qtyBadgeText" class="qty-badge">1 Conta selecionada</span>
                </div>
                <div class="qty-grid" role="group" aria-label="Quantidade de contas adquiridas">
                    <button type="button" class="qty-btn active" id="qtyBtn-1" onclick="App.setQuantity(1)">1 Conta</button>
                    <button type="button" class="qty-btn" id="qtyBtn-2" onclick="App.setQuantity(2)">2 Contas</button>
                    <button type="button" class="qty-btn" id="qtyBtn-3" onclick="App.setQuantity(3)">3 Contas</button>
                    <button type="button" class="qty-btn" id="qtyBtn-4" onclick="App.setQuantity(4)">4 Contas</button>
                </div>
            </div>

            <!-- Formulário de Validação -->
            <form id="clientAccessForm" onsubmit="App.handleClientSubmit(event)" novalidate>
                <div id="codeInputsContainer" class="inputs-stack"></div>

                <!-- Alerta Inline / Didático -->
                <div id="clientAlertBox" class="alert-box alert-error hidden" role="alert">
                    <div id="clientAlertIcon" style="flex-shrink:0; margin-top:2px;"></div>
                    <div style="flex:1;">
                        <div id="clientAlertMessage"></div>
                        <button type="button" id="quickOneAccountBtn" class="btn-quick-switch hidden" onclick="App.switchToSingleAccount()">
                            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 14 4 9 9 4"/><path d="M20 20v-7a4 4 0 0 0-4-4H4"/></svg>
                            <span>Mudar para 1 Conta</span>
                        </button>
                    </div>
                </div>

                <button type="submit" id="clientSubmitBtn" class="btn-primary">
                    <span id="clientSubmitLabel">ACESSAR MINHA CONTA</span>
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
                </button>
            </form>

            <!-- Barra de Carregamento Animada -->
            <div id="progressPanel" class="progress-panel hidden">
                <div class="progress-info">
                    <span class="progress-step-label">
                        <svg class="spinner" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#38bdf8" stroke-width="2.5" stroke-linecap="round"><path d="M21 12a9 9 0 1 1-6.219-8.56"/></svg>
                        <span id="progressStepText">Verificando autenticidade do código...</span>
                    </span>
                    <span id="progressPctText" class="progress-pct">0%</span>
                </div>
                <div class="progress-track">
                    <div id="progressBarFill" class="progress-bar"></div>
                </div>
            </div>

            <!-- Rodapé de Privacidade (Sem vazar códigos reais do lote) -->
            <div class="security-footer">
                <p class="security-line">
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#10b981" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
                    <span>Acesso individual criptografado vinculado exclusivamente ao seu código.</span>
                </p>
                <p class="security-hint">
                    Formato padrão do código: <code>APEL-00000</code> (enviado no seu comprovante de compra).
                </p>
            </div>
        </section>

        <!-- ==================================================================
             VIEW 2: ÁREA INTERNA — DADOS DA CONTA & TUTORIAL DE LOGIN
             ================================================================== -->
        <section id="view-account" class="account-view-container hidden animate-in">
            <div class="account-topbar">
                <button type="button" class="btn-ghost" onclick="App.exitAccountArea()">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>
                    <span>Sair / Consultar Outro Código</span>
                </button>
                <span id="deliveryCountBadge" class="delivery-summary-badge">
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
                    <span>1 Conta Discord Liberada</span>
                </span>
            </div>

            <!-- Cards das Contas Liberadas (1 a 4) -->
            <div id="deliveredAccountsList" style="display:flex; flex-direction:column; gap:1.25rem;"></div>

            <!-- Card Secundário: Tutorial de Login -->
            <article class="card tutorial-card">
                <div class="tutorial-header">
                    <div class="tutorial-icon-box">
                        <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
                    </div>
                    <h3 class="tutorial-title">TUTORIAL DE LOGIN — LEIA ANTES DE ACESSAR</h3>
                </div>

                <p class="tutorial-intro">🎉 OBRIGADO PELA SUA COMPRA! 🎉</p>
                <p class="tutorial-sub">Para acessar sua conta, siga os passos abaixo:</p>

                <div class="steps-list">
                    <div class="step-item">
                        <div class="step-title">1️⃣ Acesse o site:</div>
                        <a href="https://temp-mail.asia" target="_blank" rel="noopener noreferrer" class="external-link">
                            <span>https://temp-mail.asia</span>
                            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
                        </a>
                    </div>

                    <div class="step-item">
                        <div class="step-title">2️⃣ No campo de e-mail, utilize apenas o nome antes do “@”.</div>
                        <div id="tutorialDynamicUsernames"></div>
                    </div>

                    <div class="step-item">
                        <div class="step-title">3️⃣ Em seguida, selecione o domínio:</div>
                        <div id="tutorialDynamicDomain" class="tut-highlight" style="margin-top:0.25rem; font-size:0.95rem;">1secmail.asia</div>
                    </div>

                    <div class="step-item">
                        4️⃣ Clique em <strong>“Checar Mail”</strong> e aguarde o recebimento das mensagens.
                    </div>

                    <div class="step-item">
                        5️⃣ Após isso, abra o <strong>Discord</strong> e faça login utilizando o e-mail e a senha fornecidos.
                    </div>

                    <div class="step-item">
                        6️⃣ Caso o Discord solicite um código de verificação, volte ao Temp Mail e copie o código recebido na caixa de entrada.
                    </div>
                </div>

                <div class="tutorial-footer">
                    <p class="tut-success">✅ Pronto! Sua conta estará acessível.</p>
                    <p class="tut-support">📩 Em caso de dúvidas ou problemas, acione o suporte.</p>
                </div>
            </article>
        </section>

        <!-- ==================================================================
             VIEW 3: PAINEL ADMINISTRATIVO — GERENCIAMENTO DE PRODUTOS
             ================================================================== -->
        <section id="view-admin" class="admin-container hidden animate-in">
            <div class="admin-header-bar">
                <div class="admin-title-group">
                    <h2>Gerenciamento de Contas Discord</h2>
                    <p>Cadastre, edite, acompanhe o status e gerencie os códigos exclusivos de entrega.</p>
                </div>
                <div class="admin-actions-top">
                    <button type="button" class="btn-ghost" onclick="App.restoreDefaultBatch()">
                        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 4 23 10 17 10"/><path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/></svg>
                        <span>Restaurar 30 Contas Padrão</span>
                    </button>
                    <button type="button" class="btn-ghost" onclick="App.logoutAdmin()">
                        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
                        <span>Sair do Admin</span>
                    </button>
                </div>
            </div>

            <!-- Estatísticas -->
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-label">Total Cadastrado</div>
                    <div id="statTotal" class="stat-value" style="color:#fff;">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">Disponíveis</div>
                    <div id="statAvailable" class="stat-value" style="color:#34d399;">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">Utilizadas / Entregues</div>
                    <div id="statUsed" class="stat-value" style="color:#fbbf24;">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">Regra Uso Único</div>
                    <div id="statSingleUse" class="stat-value" style="color:#a5b4fc;">0</div>
                </div>
            </div>

            <!-- Formulário de Cadastro de Nova Conta -->
            <div class="card admin-form-card">
                <div class="admin-form-title">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#818cf8" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
                    <span>Cadastrar Nova Conta Discord</span>
                </div>

                <form id="adminCreateForm" onsubmit="App.handleCreateAccount(event)">
                    <div class="admin-form-grid">
                        <div class="admin-field">
                            <label class="field-label" for="newCodeInput">Código Exclusivo do Produto</label>
                            <div class="admin-code-row">
                                <input type="text" id="newCodeInput" class="admin-input" style="font-family:var(--font-mono); text-transform:uppercase;" placeholder="Ex: APEL-12345" required>
                                <button type="button" class="btn-generate" onclick="App.fillGeneratedCode('newCodeInput')">Gerar Código</button>
                            </div>
                        </div>

                        <div class="admin-field">
                            <label class="field-label" for="newProductInput">Identificação do Produto</label>
                            <input type="text" id="newProductInput" class="admin-input" value="Conta Discord — Plano 30 Dias" required>
                        </div>

                        <div class="admin-field">
                            <label class="field-label" for="newEmailInput">E-mail da Conta Discord</label>
                            <input type="email" id="newEmailInput" class="admin-input" style="font-family:var(--font-mono);" placeholder="usuario@1secmail.asia" required>
                        </div>

                        <div class="admin-field">
                            <label class="field-label" for="newPasswordInput">Senha da Conta Discord</label>
                            <input type="text" id="newPasswordInput" class="admin-input" style="font-family:var(--font-mono);" placeholder="Digite a senha da conta" required>
                        </div>
                    </div>

                    <div class="admin-form-footer">
                        <label class="checkbox-label">
                            <input type="checkbox" id="newSingleUseCheck">
                            <span>Ativar <strong>Uso Único</strong> (bloquear código automaticamente após o 1º resgate do cliente)</span>
                        </label>

                        <button type="submit" class="btn-primary" style="width:auto; padding:0.75rem 1.4rem;">
                            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
                            <span>Salvar Conta no Sistema</span>
                        </button>
                    </div>
                </form>
            </div>

            <!-- Lista de Contas Cadastradas -->
            <div class="card admin-list-card">
                <div class="admin-toolbar">
                    <div class="search-box">
                        <input type="text" id="adminSearchInput" class="admin-input" placeholder="Buscar por código ou e-mail..." oninput="App.renderAdminTable()">
                    </div>
                    <div class="filter-pills">
                        <button type="button" class="filter-pill active" id="filter-all" onclick="App.setAdminFilter('all')">Todas</button>
                        <button type="button" class="filter-pill" id="filter-available" onclick="App.setAdminFilter('available')">Disponíveis</button>
                        <button type="button" class="filter-pill" id="filter-used" onclick="App.setAdminFilter('used')">Utilizadas</button>
                    </div>
                </div>

                <div class="table-responsive">
                    <table class="admin-table">
                        <thead>
                            <tr>
                                <th>Código</th>
                                <th>E-mail da Conta</th>
                                <th>Senha</th>
                                <th>Status / Regra</th>
                                <th style="text-align:right;">Ações</th>
                            </tr>
                        </thead>
                        <tbody id="adminTableBody"></tbody>
                    </table>
                </div>
            </div>
        </section>

    </main>

    <!-- ======================================================================
         MODAL 1: AUTENTICAÇÃO DO ADMINISTRADOR
         ====================================================================== -->
    <div id="adminLoginModal" class="modal-backdrop hidden" onclick="if(event.target===this) App.closeAdminGate()">
        <div class="modal-box animate-in">
            <h3 class="modal-title">Acesso Administrativo</h3>
            <p class="modal-desc">Digite a senha de gerenciamento para cadastrar ou editar contas Discord.</p>

            <form onsubmit="App.handleAdminLogin(event)">
                <div class="admin-field">
                    <label class="field-label" for="adminPassInput">Senha do Administrador</label>
                    <input type="password" id="adminPassInput" class="admin-input" placeholder="••••••••" autocomplete="current-password">
                </div>
                <p id="adminLoginErrorMsg" class="hidden" style="color:#fca5a5; font-size:0.8rem; margin-top:0.5rem;">
                    Senha incorreta. Utilize a senha padrão de demonstração: <strong>admin123</strong>
                </p>

                <div class="modal-actions" style="justify-content:space-between; align-items:center;">
                    <button type="button" class="btn-ghost" style="font-size:0.76rem;" onclick="App.quickDemoAdmin()">Entrar (Demo)</button>
                    <div style="display:flex; gap:0.5rem;">
                        <button type="button" class="btn-ghost" onclick="App.closeAdminGate()">Cancelar</button>
                        <button type="submit" class="btn-primary" style="width:auto; padding:0.6rem 1.15rem;">Entrar</button>
                    </div>
                </div>
            </form>
        </div>
    </div>

    <!-- ======================================================================
         MODAL 2: EDIÇÃO DE CONTA CADASTRADA
         ====================================================================== -->
    <div id="adminEditModal" class="modal-backdrop hidden" onclick="if(event.target===this) App.closeEditModal()">
        <div class="modal-box animate-in" style="max-width:480px;">
            <h3 class="modal-title">Editar Conta Discord</h3>
            <p class="modal-desc">Atualize as credenciais, o código exclusivo ou o status de entrega.</p>

            <form onsubmit="App.handleSaveEdit(event)" style="display:flex; flex-direction:column; gap:0.85rem;">
                <input type="hidden" id="editOriginalCode">

                <div class="admin-field">
                    <label class="field-label" for="editCodeInput">Código Exclusivo</label>
                    <input type="text" id="editCodeInput" class="admin-input" style="font-family:var(--font-mono); text-transform:uppercase;" required>
                </div>

                <div class="admin-field">
                    <label class="field-label" for="editProductInput">Identificação do Produto</label>
                    <input type="text" id="editProductInput" class="admin-input" required>
                </div>

                <div class="admin-field">
                    <label class="field-label" for="editEmailInput">E-mail da Conta</label>
                    <input type="email" id="editEmailInput" class="admin-input" style="font-family:var(--font-mono);" required>
                </div>

                <div class="admin-field">
                    <label class="field-label" for="editPasswordInput">Senha da Conta</label>
                    <input type="text" id="editPasswordInput" class="admin-input" style="font-family:var(--font-mono);" required>
                </div>

                <div style="display:flex; flex-direction:column; gap:0.5rem; margin-top:0.25rem;">
                    <label class="checkbox-label">
                        <input type="checkbox" id="editSingleUseCheck">
                        <span>Uso Único (bloquear após o 1º resgate)</span>
                    </label>
                    <label class="checkbox-label">
                        <input type="checkbox" id="editUsedCheck">
                        <span>Marcar como já utilizada / entregue</span>
                    </label>
                </div>

                <div class="modal-actions">
                    <button type="button" class="btn-ghost" onclick="App.closeEditModal()">Cancelar</button>
                    <button type="submit" class="btn-primary" style="width:auto; padding:0.65rem 1.25rem;">Salvar Alterações</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ======================================================================
         MODAL 3: CONFIRMAÇÃO DE EXCLUSÃO / RESTAURAÇÃO
         ====================================================================== -->
    <div id="confirmModal" class="modal-backdrop hidden" onclick="if(event.target===this) App.closeConfirmModal()">
        <div class="modal-box animate-in">
            <h3 id="confirmModalTitle" class="modal-title">Confirmar Ação</h3>
            <p id="confirmModalDesc" class="modal-desc">Tem certeza que deseja continuar?</p>
            <div class="modal-actions">
                <button type="button" class="btn-ghost" onclick="App.closeConfirmModal()">Cancelar</button>
                <button type="button" id="confirmModalBtn" class="btn-primary" style="width:auto; padding:0.65rem 1.2rem; background:var(--accent-red);">Confirmar</button>
            </div>
        </div>
    </div>

    <!-- Container de Toasts -->
    <div id="toastContainer" class="toast-container" aria-live="polite"></div>

    <!-- Rodapé Global -->
    <footer class="footer">
        Discord Vault &copy; 2026 — Sistema de Entrega Individual Automatizada. Todos os direitos reservados.
    </footer>

    <!-- ======================================================================
         10. LÓGICA DO SISTEMA (MÓDULO ENCAPSULADO & PERSISTENTE)
         ====================================================================== -->
    <script>
        const App = (function () {
            'use strict';

            const STORAGE_KEY = 'discord_vault_accounts_v3';
            const ADMIN_PASS = 'admin123';

            // Lote completo dos 30 registros exclusivos (1-para-1)
            const DEFAULT_ACCOUNTS = [
                { code: 'APEL-48291', email: 'nexusstore01@1secmail.asia', password: '@VortexKey92', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-93714', email: 'darkshop02@1secmail.asia', password: '#ShadowPass84', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-16482', email: 'alphavault03@1secmail.asia', password: '$CyberLock63', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-75930', email: 'primehub04@1secmail.asia', password: '@NitroGuard49', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-30857', email: 'stormdrop05@1secmail.asia', password: '#ThunderBox77', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-62194', email: 'krypton06@1secmail.asia', password: '$PulseShield35', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-89423', email: 'zenithacc07@1secmail.asia', password: '@OmegaCore58', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-51768', email: 'hypernode08@1secmail.asia', password: '#FluxGate91', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-24095', email: 'titanbox09@1secmail.asia', password: '$IronVault26', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-67312', email: 'novastore10@1secmail.asia', password: '@SolarisKey80', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-90541', email: 'spectre11@1secmail.asia', password: '#GhostLine44', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-38276', email: 'apexdrop12@1secmail.asia', password: '$SummitPass69', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-71904', email: 'cobaltacc13@1secmail.asia', password: '@BlueSpark53', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-15689', email: 'phantom14@1secmail.asia', password: '#StealthBit97', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-83240', email: 'orionhub15@1secmail.asia', password: '$StarLink31', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-49715', email: 'venomstore16@1secmail.asia', password: '@ToxinCode74', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-60832', email: 'frostbyte17@1secmail.asia', password: '#IceShard88', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-27496', email: 'blazeacc18@1secmail.asia', password: '$FlameCore42', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-95128', email: 'echovault19@1secmail.asia', password: '@SoundWave65', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-53607', email: 'matrixdrop20@1secmail.asia', password: '#CodeGrid19', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-81943', email: 'vanguard21@1secmail.asia', password: '$FrontLine83', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-34570', email: 'pulseacc22@1secmail.asia', password: '@BeatLock50', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-78219', email: 'astralhub23@1secmail.asia', password: '#CosmoKey72', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-12984', email: 'roguebox24@1secmail.asia', password: '$OutlawPass39', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-65431', email: 'quantum25@1secmail.asia', password: '@AtomShift96', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-40892', email: 'eclipse26@1secmail.asia', password: '#DarkMoon61', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-87156', email: 'stratos27@1secmail.asia', password: '$SkyVault28', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-29364', email: 'helixacc28@1secmail.asia', password: '@DnaStrand85', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-74018', email: 'onyxstore29@1secmail.asia', password: '#BlackGem47', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false },
                { code: 'APEL-56793', email: 'aegisdrop30@1secmail.asia', password: '$ShieldMax90', product: 'Conta Discord — Plano 30 Dias', singleUse: false, used: false }
            ];

            // Estado privado da aplicação (nunca exposto via URL/hash)
            let accountsDB = [];
            let selectedQty = 1;
            let activeSessionAccounts = [];
            let revealedClientPasswords = new Set();
            let revealedAdminPasswords = new Set();
            let adminAuthenticated = false;
            let adminFilter = 'all';
            let confirmCallback = null;

            // ==================================================================
            // PERSISTÊNCIA & REPOSITÓRIO SEGURO
            // ==================================================================
            function loadDatabase() {
                try {
                    const raw = localStorage.getItem(STORAGE_KEY);
                    if (raw) {
                        const parsed = JSON.parse(raw);
                        if (Array.isArray(parsed) && parsed.length > 0) {
                            accountsDB = parsed;
                            return;
                        }
                    }
                } catch (err) {
                    console.warn('Fallback para armazenamento em memória:', err);
                }
                accountsDB = JSON.parse(JSON.stringify(DEFAULT_ACCOUNTS));
                saveDatabase();
            }

            function saveDatabase() {
                try {
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(accountsDB));
                } catch (err) {
                    console.warn('Não foi possível gravar no localStorage:', err);
                }
            }

            // ==================================================================
            // UTILITÁRIOS DE SEGURANÇA & UI
            // ==================================================================
            function escapeHTML(str) {
                return String(str)
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/"/g, '&quot;')
                    .replace(/'/g, '&#39;');
            }

            function delay(ms) {
                return new Promise(resolve => setTimeout(resolve, ms));
            }

            function showToast(message, type = 'info') {
                const container = document.getElementById('toastContainer');
                const toast = document.createElement('div');
                toast.className = `toast ${type}`;
                toast.textContent = message;
                container.appendChild(toast);

                setTimeout(() => {
                    toast.style.opacity = '0';
                    toast.style.transform = 'translateY(8px)';
                    toast.style.transition = 'all 0.25s ease';
                    setTimeout(() => toast.remove(), 260);
                }, 3200);
            }

            function copyText(text, btnEl) {
                const textarea = document.createElement('textarea');
                textarea.value = text;
                textarea.setAttribute('readonly', '');
                textarea.style.position = 'fixed';
                textarea.style.opacity = '0';
                document.body.appendChild(textarea);
                textarea.select();

                let ok = false;
                try {
                    ok = document.execCommand('copy');
                } catch (e) {
                    ok = false;
                }
                document.body.removeChild(textarea);

                if (ok) {
                    showToast('Copiado para a área de transferência!', 'success');
                    if (btnEl) {
                        const originalHTML = btnEl.innerHTML;
                        btnEl.classList.add('copied');
                        btnEl.innerHTML = `<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Copiado!</span>`;
                        setTimeout(() => {
                            btnEl.classList.remove('copied');
                            btnEl.innerHTML = originalHTML;
                        }, 1800);
                    }
                } else {
                    showToast('Selecione e copie manualmente.', 'warning');
                }
            }

            function switchView(viewName) {
                document.getElementById('view-client').classList.add('hidden');
                document.getElementById('view-account').classList.add('hidden');
                document.getElementById('view-admin').classList.add('hidden');

                // Proteção de rota: impede abrir view-account sem sessão validada
                if (viewName === 'account' && activeSessionAccounts.length === 0) {
                    viewName = 'client';
                }
                // Proteção de rota: impede abrir view-admin sem login
                if (viewName === 'admin' && !adminAuthenticated) {
                    viewName = 'client';
                }

                const target = document.getElementById(`view-${viewName}`);
                if (target) {
                    target.classList.remove('hidden');
                }
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            // ==================================================================
            // TELA INICIAL — SELETOR (1 A 4) & VALIDAÇÃO DIDÁTICA
            // ==================================================================
            function setQuantity(qty) {
                const preserved = [];
                for (let i = 0; i < selectedQty; i++) {
                    const el = document.getElementById(`codeField-${i}`);
                    if (el) preserved.push(el.value);
                }

                selectedQty = qty;

                for (let n = 1; n <= 4; n++) {
                    const btn = document.getElementById(`qtyBtn-${n}`);
                    if (btn) {
                        btn.classList.toggle('active', n === qty);
                    }
                }

                document.getElementById('qtyBadgeText').textContent =
                    qty === 1 ? '1 Conta selecionada' : `${qty} Contas selecionadas`;

                document.getElementById('clientSubmitLabel').textContent =
                    qty === 1 ? 'ACESSAR MINHA CONTA' : `ACESSAR MINHAS ${qty} CONTAS`;

                const container = document.getElementById('codeInputsContainer');
                let html = '';
                for (let i = 0; i < qty; i++) {
                    const labelText = qty === 1
                        ? 'Código Exclusivo do Produto'
                        : `Código da Conta #0${i + 1}`;
                    const val = escapeHTML(preserved[i] || '');
                    html += `
                        <div class="input-group">
                            <label class="field-label" for="codeField-${i}">${labelText}</label>
                            <div class="input-wrap">
                                <span class="input-icon">
                                    <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
                                </span>
                                <input
                                    type="text"
                                    id="codeField-${i}"
                                    class="code-input"
                                    value="${val}"
                                    placeholder="APEL-00000"
                                    autocomplete="off"
                                    spellcheck="false"
                                    oninput="App.onCodeInput(this)"
                                >
                            </div>
                        </div>
                    `;
                }
                container.innerHTML = html;
                hideClientAlert();
            }

            function onCodeInput(inputEl) {
                inputEl.value = inputEl.value.toUpperCase().replace(/\s+/g, '');
                clearInputStates();
                hideClientAlert();
            }

            function clearInputStates() {
                for (let i = 0; i < selectedQty; i++) {
                    const el = document.getElementById(`codeField-${i}`);
                    if (el) {
                        el.classList.remove('input-error', 'input-duplicate');
                    }
                }
            }

            function markInputs(indices, cssClass) {
                clearInputStates();
                indices.forEach(idx => {
                    const el = document.getElementById(`codeField-${idx}`);
                    if (el) el.classList.add(cssClass);
                });
            }

            function showClientAlert(message, type = 'error', allowSwitchToOne = false) {
                const box = document.getElementById('clientAlertBox');
                const iconEl = document.getElementById('clientAlertIcon');
                const msgEl = document.getElementById('clientAlertMessage');
                const switchBtn = document.getElementById('quickOneAccountBtn');

                box.className = `alert-box ${type === 'duplicate' ? 'alert-duplicate' : 'alert-error'}`;
                msgEl.textContent = message;

                if (type === 'duplicate') {
                    iconEl.innerHTML = `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#f59e0b" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>`;
                } else {
                    iconEl.innerHTML = `<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#ef4444" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>`;
                }

                if (allowSwitchToOne && selectedQty > 1) {
                    switchBtn.classList.remove('hidden');
                } else {
                    switchBtn.classList.add('hidden');
                }

                box.classList.remove('hidden');
            }

            function hideClientAlert() {
                document.getElementById('clientAlertBox').classList.add('hidden');
                document.getElementById('quickOneAccountBtn').classList.add('hidden');
            }

            function switchToSingleAccount() {
                let firstNonEmpty = '';
                for (let i = 0; i < selectedQty; i++) {
                    const el = document.getElementById(`codeField-${i}`);
                    if (el && el.value.trim()) {
                        firstNonEmpty = el.value.trim();
                        break;
                    }
                }
                setQuantity(1);
                const firstInput = document.getElementById('codeField-0');
                if (firstInput && firstNonEmpty) {
                    firstInput.value = firstNonEmpty;
                }
                showToast('Alterado para 1 Conta!', 'info');
            }

            async function handleClientSubmit(event) {
                event.preventDefault();
                hideClientAlert();
                clearInputStates();

                const codes = [];
                const emptyIndices = [];

                for (let i = 0; i < selectedQty; i++) {
                    const el = document.getElementById(`codeField-${i}`);
                    const val = el ? el.value.trim().toUpperCase() : '';
                    codes.push(val);
                    if (!val) emptyIndices.push(i);
                }

                // 1. Verifica campos vazios
                if (emptyIndices.length > 0) {
                    markInputs(emptyIndices, 'input-error');
                    if (selectedQty === 1) {
                        showClientAlert('Por favor, insira o código exclusivo do seu produto para continuar.');
                    } else {
                        const faltando = emptyIndices.map(i => `Conta #0${i + 1}`).join(', ');
                        showClientAlert(`Preencha todos os ${selectedQty} códigos (${faltando}) ou mude a opção acima para 1 Conta.`, 'error', true);
                    }
                    const firstEmptyEl = document.getElementById(`codeField-${emptyIndices[0]}`);
                    if (firstEmptyEl) firstEmptyEl.focus();
                    return;
                }

                // 2. Bloqueio didático contra códigos repetidos (ex: APEL-9070 e APEL-9070)
                const seen = new Map();
                let dupCode = null;
                let dupIndices = [];

                codes.forEach((c, idx) => {
                    if (seen.has(c)) {
                        dupCode = c;
                        dupIndices = [seen.get(c), idx];
                    } else {
                        seen.set(c, idx);
                    }
                });

                if (dupCode) {
                    markInputs(dupIndices, 'input-duplicate');
                    showClientAlert(
                        `Você inseriu o código "${dupCode}" repetido. Cada conta possui um código diferente! Coloque códigos diferentes nos campos acima ou mude sua opção para 1 Conta.`,
                        'duplicate',
                        true
                    );
                    return;
                }

                // 3. Animação de validação com barra de progresso em etapas
                const submitBtn = document.getElementById('clientSubmitBtn');
                const progressPanel = document.getElementById('progressPanel');
                const progressFill = document.getElementById('progressBarFill');
                const progressText = document.getElementById('progressStepText');
                const progressPct = document.getElementById('progressPctText');

                submitBtn.disabled = true;
                progressPanel.classList.remove('hidden');

                const setProgress = (pct, label) => {
                    progressFill.style.width = `${pct}%`;
                    progressPct.textContent = `${pct}%`;
                    progressText.textContent = label;
                };

                try {
                    setProgress(25, selectedQty === 1 ? 'Verificando autenticidade do código...' : `Verificando autenticidade dos ${selectedQty} códigos...`);
                    await delay(360);

                    // Valida existência e disponibilidade de todos os códigos antes de liberar
                    const matchedRecords = [];
                    for (let i = 0; i < codes.length; i++) {
                        const code = codes[i];
                        const record = accountsDB.find(item => item.code.toUpperCase() === code);

                        if (!record) {
                            markInputs([i], 'input-error');
                            const prefix = selectedQty > 1 ? `Conta #0${i + 1}: ` : '';
                            showClientAlert(`${prefix}Não foi possível localizar o produto para o código "${code}". Confira se digitou corretamente.`);
                            return;
                        }

                        if (record.singleUse && record.used) {
                            markInputs([i], 'input-error');
                            const prefix = selectedQty > 1 ? `Conta #0${i + 1}: ` : '';
                            showClientAlert(`${prefix}O código "${code}" é de uso único e já foi utilizado anteriormente.`);
                            return;
                        }

                        matchedRecords.push(record);
                    }

                    setProgress(65, 'Confirmando vínculo exclusivo das credenciais...');
                    await delay(360);

                    // Marca os registros acessados no banco persistente
                    matchedRecords.forEach(rec => {
                        rec.used = true;
                    });
                    saveDatabase();

                    setProgress(100, 'Preparando área exclusiva do cliente...');
                    await delay(300);

                    // Limpa os campos de entrada e inicia sessão isolada
                    for (let i = 0; i < selectedQty; i++) {
                        const el = document.getElementById(`codeField-${i}`);
                        if (el) el.value = '';
                    }

                    openAccountArea(matchedRecords);
                } finally {
                    submitBtn.disabled = false;
                    progressPanel.classList.add('hidden');
                    progressFill.style.width = '0%';
                }
            }

            // ==================================================================
            // ÁREA INTERNA — EXIBIÇÃO DAS CREDENCIAIS & TUTORIAL DINÂMICO
            // ==================================================================
            function openAccountArea(records) {
                activeSessionAccounts = records.map(r => ({ ...r }));
                revealedClientPasswords.clear();

                const total = activeSessionAccounts.length;
                document.getElementById('deliveryCountBadge').innerHTML = `
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
                    <span>${total === 1 ? '1 Conta Discord Liberada' : `${total} Contas Discord Liberadas`}</span>
                `;

                const listEl = document.getElementById('deliveredAccountsList');
                listEl.innerHTML = activeSessionAccounts.map((acc, index) => {
                    const cardTitle = total === 1 ? 'SUA CONTA DISCORD' : `SUA CONTA DISCORD #0${index + 1}`;
                    return `
                        <article class="card card-accent-top account-card">
                            <div class="account-card-header">
                                <div class="account-card-identity">
                                    <div class="discord-badge-icon">
                                        <svg width="28" height="28" viewBox="0 0 127.14 96.36" fill="#ffffff" aria-hidden="true">
                                            <path d="M107.7,8.07A105.15,105.15,0,0,0,81.47,0a72.06,72.06,0,0,0-3.36,6.83A97.68,97.68,0,0,0,49,6.83,72.37,72.37,0,0,0,45.64,0,105.89,105.89,0,0,0,19.39,8.09C2.79,32.65-1.71,56.6.54,80.21h0A105.73,105.73,0,0,0,32.71,96.36,77.7,77.7,0,0,0,39.6,85.25a68.42,68.42,0,0,1-10.85-5.18c.91-.66,1.8-1.34,2.66-2a75.57,75.57,0,0,0,64.32,0c.87.71,1.76,1.39,2.66,2a68.68,68.68,0,0,1-10.87,5.19,77,77,0,0,0,6.89,11.1A105.25,105.25,0,0,0,126.6,80.22h0C129.24,52.84,122.09,29.11,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53s5-12.74,11.43-12.74S54,46,53.89,53,48.84,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.25,60,73.25,53s5-12.74,11.44-12.74S96.23,46,96.12,53,91.08,65.69,84.69,65.69Z"/>
                                        </svg>
                                    </div>
                                    <div>
                                        <h2 class="account-card-title">${cardTitle}</h2>
                                        <p class="account-card-product">${escapeHTML(acc.product || 'Conta Discord — Plano 30 Dias')}</p>
                                    </div>
                                </div>

                                <div class="account-badges">
                                    <span class="code-pill">${escapeHTML(acc.code)}</span>
                                    <span class="status-pill-active">
                                        <span class="status-dot"></span>
                                        Entrega Confirmada
                                    </span>
                                </div>
                            </div>

                            <div class="cred-fields">
                                <!-- E-mail -->
                                <div class="cred-row">
                                    <span class="field-label">E-mail da Conta</span>
                                    <div class="cred-control">
                                        <div class="cred-value-box">
                                            <div class="cred-value-left">
                                                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#818cf8" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" style="flex-shrink:0;"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
                                                <span class="cred-text">${escapeHTML(acc.email)}</span>
                                            </div>
                                        </div>
                                        <button type="button" class="btn-copy" onclick="App.copyClientCredential(${index}, 'email', this)">
                                            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
                                            <span>Copiar E-mail</span>
                                        </button>
                                    </div>
                                </div>

                                <!-- Senha -->
                                <div class="cred-row">
                                    <span class="field-label">Senha da Conta</span>
                                    <div class="cred-control">
                                        <div class="cred-value-box">
                                            <div class="cred-value-left">
                                                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#a78bfa" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round" style="flex-shrink:0;"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                                                <span id="clientPassDisplay-${index}" class="cred-text">••••••••••••</span>
                                            </div>
                                            <button type="button" id="clientTogglePassBtn-${index}" class="btn-icon-toggle" title="Revelar ou ocultar senha" onclick="App.toggleClientPassword(${index})">
                                                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
                                            </button>
                                        </div>
                                        <button type="button" class="btn-copy" style="background:rgba(124,58,237,0.18); border-color:rgba(124,58,237,0.38); color:#ddd6fe;" onclick="App.copyClientCredential(${index}, 'password', this)">
                                            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
                                            <span>Copiar Senha</span>
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </article>
                    `;
                }).join('');

                // Atualiza Tutorial Dinâmico com o Username e Domínio reais da(s) conta(s)
                const tutUsersEl = document.getElementById('tutorialDynamicUsernames');
                const domains = new Set();

                if (total === 1) {
                    const parts = activeSessionAccounts[0].email.split('@');
                    const userPart = parts[0] || '';
                    const domPart = parts[1] || '1secmail.asia';
                    domains.add(domPart);

                    tutUsersEl.innerHTML = `
                        <div class="tut-example-box">
                            <div>Seu E-mail: <span style="font-family:var(--font-mono); color:#fff;">${escapeHTML(activeSessionAccounts[0].email)}</span></div>
                            <div>
                                Username: <span class="tut-highlight">${escapeHTML(userPart)}</span>
                                <button type="button" class="mini-copy-btn" onclick="App.copyRaw('${escapeHTML(userPart)}', this)">Copiar Username</button>
                            </div>
                        </div>
                    `;
                } else {
                    tutUsersEl.innerHTML = `
                        <div class="tut-table-wrap">
                            <table class="tut-table">
                                <thead>
                                    <tr>
                                        <th>Conta</th>
                                        <th>Username (antes do @)</th>
                                        <th>Domínio</th>
                                        <th style="text-align:right;">Ação</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    ${activeSessionAccounts.map((acc, idx) => {
                                        const parts = acc.email.split('@');
                                        const u = parts[0] || '';
                                        const d = parts[1] || '1secmail.asia';
                                        domains.add(d);
                                        return `
                                            <tr>
                                                <td style="font-weight:700; color:#fff;">#0${idx + 1}</td>
                                                <td><span class="tut-highlight">${escapeHTML(u)}</span></td>
                                                <td style="font-family:var(--font-mono); color:var(--text-secondary);">${escapeHTML(d)}</td>
                                                <td style="text-align:right;">
                                                    <button type="button" class="mini-copy-btn" onclick="App.copyRaw('${escapeHTML(u)}', this)">Copiar</button>
                                                </td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        </div>
                    `;
                }

                document.getElementById('tutorialDynamicDomain').textContent = Array.from(domains).join(' / ');

                switchView('account');
                showToast(
                    total === 1 ? 'Conta Discord liberada com sucesso!' : `${total} contas Discord liberadas com sucesso!`,
                    'success'
                );
            }

            function toggleClientPassword(index) {
                const acc = activeSessionAccounts[index];
                if (!acc) return;

                const displayEl = document.getElementById(`clientPassDisplay-${index}`);
                const btnEl = document.getElementById(`clientTogglePassBtn-${index}`);

                if (revealedClientPasswords.has(index)) {
                    revealedClientPasswords.delete(index);
                    displayEl.textContent = '••••••••••••';
                    btnEl.innerHTML = `<svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>`;
                } else {
                    revealedClientPasswords.add(index);
                    displayEl.textContent = acc.password;
                    btnEl.innerHTML = `<svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="#38bdf8" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"/><line x1="1" y1="1" x2="23" y2="23"/></svg>`;
                }
            }

            function copyClientCredential(index, field, btnEl) {
                const acc = activeSessionAccounts[index];
                if (!acc) return;
                copyText(field === 'email' ? acc.email : acc.password, btnEl);
            }

            function exitAccountArea() {
                activeSessionAccounts = [];
                revealedClientPasswords.clear();
                document.getElementById('deliveredAccountsList').innerHTML = '';
                switchView('client');
            }

            // ==================================================================
            // PAINEL ADMINISTRATIVO (CRUD COMPLETO & AUTENTICAÇÃO)
            // ==================================================================
            function openAdminGate() {
                if (adminAuthenticated) {
                    switchView('admin');
                    renderAdminDashboard();
                    return;
                }
                document.getElementById('adminPassInput').value = '';
                document.getElementById('adminLoginErrorMsg').classList.add('hidden');
                document.getElementById('adminLoginModal').classList.remove('hidden');
                setTimeout(() => document.getElementById('adminPassInput').focus(), 60);
            }

            function closeAdminGate() {
                document.getElementById('adminLoginModal').classList.add('hidden');
            }

            function handleAdminLogin(event) {
                event.preventDefault();
                const pass = document.getElementById('adminPassInput').value;
                if (pass === ADMIN_PASS) {
                    adminAuthenticated = true;
                    closeAdminGate();
                    switchView('admin');
                    renderAdminDashboard();
                    showToast('Acesso administrativo liberado.', 'success');
                } else {
                    document.getElementById('adminLoginErrorMsg').classList.remove('hidden');
                }
            }

            function quickDemoAdmin() {
                adminAuthenticated = true;
                closeAdminGate();
                switchView('admin');
                renderAdminDashboard();
                showToast('Entrou no Painel Administrativo (Modo Demo).', 'info');
            }

            function logoutAdmin() {
                adminAuthenticated = false;
                switchView('client');
                showToast('Sessão administrativa encerrada.', 'info');
            }

            function generateUniqueCode() {
                let candidate = '';
                do {
                    const num = Math.floor(10000 + Math.random() * 90000);
                    candidate = `APEL-${num}`;
                } while (accountsDB.some(a => a.code === candidate));
                return candidate;
            }

            function fillGeneratedCode(inputId) {
                const el = document.getElementById(inputId);
                if (el) el.value = generateUniqueCode();
            }

            function handleCreateAccount(event) {
                event.preventDefault();
                const code = document.getElementById('newCodeInput').value.trim().toUpperCase();
                const product = document.getElementById('newProductInput').value.trim() || 'Conta Discord — Plano 30 Dias';
                const email = document.getElementById('newEmailInput').value.trim();
                const password = document.getElementById('newPasswordInput').value.trim();
                const singleUse = document.getElementById('newSingleUseCheck').checked;

                if (!code || !email || !password) {
                    showToast('Preencha código, e-mail e senha.', 'error');
                    return;
                }

                if (accountsDB.some(a => a.code.toUpperCase() === code)) {
                    showToast(`O código "${code}" já está cadastrado no sistema!`, 'error');
                    return;
                }

                accountsDB.unshift({
                    code,
                    email,
                    password,
                    product,
                    singleUse,
                    used: false
                });
                saveDatabase();

                document.getElementById('newCodeInput').value = '';
                document.getElementById('newEmailInput').value = '';
                document.getElementById('newPasswordInput').value = '';
                document.getElementById('newSingleUseCheck').checked = false;

                renderAdminDashboard();
                showToast(`Conta ${code} cadastrada com sucesso!`, 'success');
            }

            function setAdminFilter(filter) {
                adminFilter = filter;
                ['all', 'available', 'used'].forEach(f => {
                    const btn = document.getElementById(`filter-${f}`);
                    if (btn) btn.classList.toggle('active', f === filter);
                });
                renderAdminTable();
            }

            function renderAdminDashboard() {
                const total = accountsDB.length;
                const usedCount = accountsDB.filter(a => a.used).length;
                const availableCount = total - usedCount;
                const singleCount = accountsDB.filter(a => a.singleUse).length;

                document.getElementById('statTotal').textContent = total;
                document.getElementById('statAvailable').textContent = availableCount;
                document.getElementById('statUsed').textContent = usedCount;
                document.getElementById('statSingleUse').textContent = singleCount;

                renderAdminTable();
            }

            function renderAdminTable() {
                const query = (document.getElementById('adminSearchInput').value || '').trim().toLowerCase();
                const tbody = document.getElementById('adminTableBody');

                const filtered = accountsDB.filter(item => {
                    if (adminFilter === 'available' && item.used) return false;
                    if (adminFilter === 'used' && !item.used) return false;
                    if (query) {
                        const matchCode = item.code.toLowerCase().includes(query);
                        const matchEmail = item.email.toLowerCase().includes(query);
                        return matchCode || matchEmail;
                    }
                    return true;
                });

                if (filtered.length === 0) {
                    tbody.innerHTML = `
                        <tr>
                            <td colspan="5" style="text-align:center; padding:2rem; color:var(--text-muted);">
                                Nenhuma conta encontrada com os filtros atuais.
                            </td>
                        </tr>
                    `;
                    return;
                }

                tbody.innerHTML = filtered.map(acc => {
                    const isRevealed = revealedAdminPasswords.has(acc.code);
                    const passText = isRevealed ? escapeHTML(acc.password) : '••••••••••';
                    return `
                        <tr>
                            <td style="font-family:var(--font-mono); font-weight:700; color:#a5b4fc; white-space:nowrap;">
                                ${escapeHTML(acc.code)}
                            </td>
                            <td style="font-family:var(--font-mono); color:#e2e8f0;">
                                ${escapeHTML(acc.email)}
                            </td>
                            <td style="font-family:var(--font-mono); white-space:nowrap;">
                                <span>${passText}</span>
                                <button type="button" class="mini-copy-btn" onclick="App.toggleAdminRowPass('${escapeHTML(acc.code)}')">
                                    ${isRevealed ? 'Ocultar' : 'Ver'}
                                </button>
                            </td>
                            <td>
                                <div style="display:flex; flex-wrap:wrap; gap:0.35rem;">
                                    ${acc.used
                                        ? '<span class="badge badge-used">Utilizada</span>'
                                        : '<span class="badge badge-available">Disponível</span>'}
                                    ${acc.singleUse
                                        ? '<span class="badge badge-single">Uso Único</span>'
                                        : ''}
                                </div>
                            </td>
                            <td>
                                <div class="row-actions" style="justify-content:flex-end;">
                                    <button type="button" class="action-btn" title="Copiar mensagem de entrega para o cliente" onclick="App.copyDeliverySnippet('${escapeHTML(acc.code)}')">
                                        Copiar Entrega
                                    </button>
                                    <button type="button" class="action-btn" title="Alternar status Disponível/Utilizada" onclick="App.toggleAccountUsed('${escapeHTML(acc.code)}')">
                                        ${acc.used ? 'Reativar' : 'Marcar Usada'}
                                    </button>
                                    <button type="button" class="action-btn" onclick="App.openEditModal('${escapeHTML(acc.code)}')">
                                        Editar
                                    </button>
                                    <button type="button" class="action-btn danger" onclick="App.askDeleteAccount('${escapeHTML(acc.code)}')">
                                        Excluir
                                    </button>
                                </div>
                            </td>
                        </tr>
                    `;
                }).join('');
            }

            function toggleAdminRowPass(code) {
                if (revealedAdminPasswords.has(code)) {
                    revealedAdminPasswords.delete(code);
                } else {
                    revealedAdminPasswords.add(code);
                }
                renderAdminTable();
            }

            function copyDeliverySnippet(code) {
                const msg = `🎉 Obrigado pela sua compra!\nSeu código exclusivo de acesso ao painel: ${code}\nAcesse o sistema e insira seu código para visualizar sua conta Discord e o tutorial de login.`;
                copyText(msg);
            }

            function toggleAccountUsed(code) {
                const item = accountsDB.find(a => a.code === code);
                if (!item) return;
                item.used = !item.used;
                saveDatabase();
                renderAdminDashboard();
                showToast(`Status de ${code} atualizado.`, 'info');
            }

            function openEditModal(code) {
                const item = accountsDB.find(a => a.code === code);
                if (!item) return;

                document.getElementById('editOriginalCode').value = item.code;
                document.getElementById('editCodeInput').value = item.code;
                document.getElementById('editProductInput').value = item.product || 'Conta Discord — Plano 30 Dias';
                document.getElementById('editEmailInput').value = item.email;
                document.getElementById('editPasswordInput').value = item.password;
                document.getElementById('editSingleUseCheck').checked = !!item.singleUse;
                document.getElementById('editUsedCheck').checked = !!item.used;

                document.getElementById('adminEditModal').classList.remove('hidden');
            }

            function closeEditModal() {
                document.getElementById('adminEditModal').classList.add('hidden');
            }

            function handleSaveEdit(event) {
                event.preventDefault();
                const originalCode = document.getElementById('editOriginalCode').value;
                const newCode = document.getElementById('editCodeInput').value.trim().toUpperCase();
                const product = document.getElementById('editProductInput').value.trim() || 'Conta Discord — Plano 30 Dias';
                const email = document.getElementById('editEmailInput').value.trim();
                const password = document.getElementById('editPasswordInput').value.trim();
                const singleUse = document.getElementById('editSingleUseCheck').checked;
                const used = document.getElementById('editUsedCheck').checked;

                if (newCode !== originalCode && accountsDB.some(a => a.code.toUpperCase() === newCode)) {
                    showToast(`Já existe outra conta com o código "${newCode}".`, 'error');
                    return;
                }

                const idx = accountsDB.findIndex(a => a.code === originalCode);
                if (idx !== -1) {
                    accountsDB[idx] = { code: newCode, product, email, password, singleUse, used };
                    saveDatabase();
                    closeEditModal();
                    renderAdminDashboard();
                    showToast(`Conta ${newCode} atualizada com sucesso!`, 'success');
                }
            }

            function openConfirmModal(title, desc, onConfirm) {
                document.getElementById('confirmModalTitle').textContent = title;
                document.getElementById('confirmModalDesc').textContent = desc;
                confirmCallback = onConfirm;
                document.getElementById('confirmModal').classList.remove('hidden');
            }

            function closeConfirmModal() {
                document.getElementById('confirmModal').classList.add('hidden');
                confirmCallback = null;
            }

            function askDeleteAccount(code) {
                openConfirmModal(
                    'Excluir Conta Discord',
                    `Deseja realmente remover o código "${code}" e suas credenciais do sistema?`,
                    () => {
                        accountsDB = accountsDB.filter(a => a.code !== code);
                        saveDatabase();
                        renderAdminDashboard();
                        showToast(`Conta ${code} excluída.`, 'warning');
                    }
                );
            }

            function restoreDefaultBatch() {
                openConfirmModal(
                    'Restaurar 30 Contas Padrão',
                    'Isso irá restaurar os 30 códigos e credenciais originais (@1secmail.asia) e resetar o status de uso. Deseja continuar?',
                    () => {
                        accountsDB = JSON.parse(JSON.stringify(DEFAULT_ACCOUNTS));
                        saveDatabase();
                        renderAdminDashboard();
                        showToast('Lote padrão de 30 contas restaurado com sucesso!', 'success');
                    }
                );
            }

            // ==================================================================
            // INICIALIZAÇÃO
            // ==================================================================
            function init() {
                loadDatabase();
                setQuantity(1);

                document.getElementById('confirmModalBtn').addEventListener('click', () => {
                    if (typeof confirmCallback === 'function') {
                        confirmCallback();
                    }
                    closeConfirmModal();
                });
            }

            document.addEventListener('DOMContentLoaded', init);

            return {
                goHome: () => {
                    activeSessionAccounts = [];
                    switchView('client');
                },
                setQuantity,
                onCodeInput,
                switchToSingleAccount,
                handleClientSubmit,
                toggleClientPassword,
                copyClientCredential,
                copyRaw: copyText,
                exitAccountArea,
                openAdminGate,
                closeAdminGate,
                handleAdminLogin,
                quickDemoAdmin,
                logoutAdmin,
                fillGeneratedCode,
                handleCreateAccount,
                setAdminFilter,
                renderAdminTable,
                toggleAdminRowPass,
                copyDeliverySnippet,
                toggleAccountUsed,
                openEditModal,
                closeEditModal,
                handleSaveEdit,
                askDeleteAccount,
                restoreDefaultBatch,
                closeConfirmModal
            };
        })();
    </script>
</body>
</html>
