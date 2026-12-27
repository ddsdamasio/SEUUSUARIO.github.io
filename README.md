<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Invoice Studio</title>

<style>
:root {
    --accent: #e9ad63;
    --ink: #20252b;
    --muted: #69717b;
    --line: #e4e7eb;
    --bg: #f4f6f8;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font: 14px/1.45 Inter, Arial, sans-serif;
}

.topbar {
    background: #17212b;
    color: #fff;
    padding: 15px 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
}

.brand {
    font-size: 18px;
    font-weight: 750;
}

.brand span {
    color: #f1bd7d;
}

.top-actions {
    display: flex;
    gap: 9px;
    flex-wrap: wrap;
}

button {
    border: 0;
    border-radius: 8px;
    padding: 10px 14px;
    font-weight: 650;
    cursor: pointer;
    font-size: 13px;
}

.primary {
    background: var(--accent);
    color: #1d242b;
}

.secondary {
    background: #fff;
    color: #26313b;
}

.darkbtn {
    background: #33414e;
    color: #fff;
}

.danger {
    background: #fff0ef;
    color: #a52e27;
}

.layout {
    max-width: 1500px;
    margin: 22px auto;
    padding: 0 18px;
    display: grid;
    grid-template-columns: minmax(330px, 440px) minmax(500px, 1fr);
    gap: 22px;
    align-items: start;
}

.panel {
    background: #fff;
    border: 1px solid #e7eaee;
    border-radius: 13px;
    box-shadow: 0 5px 22px #1c2b3a0b;
    overflow: hidden;
}

.panel-head {
    padding: 17px 19px;
    border-bottom: 1px solid var(--line);
    font-weight: 750;
    font-size: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.editor {
    padding: 17px 19px;
    max-height: calc(100vh - 150px);
    overflow: auto;
}

.section {
    padding-bottom: 17px;
    margin-bottom: 17px;
    border-bottom: 1px solid var(--line);
}

.section:last-child {
    border: 0;
    margin: 0;
}

.section h3 {
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: .8px;
    color: #69717b;
    margin: 0 0 12px;
}

.grid2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
}

.field {
    margin-bottom: 10px;
}

.field label {
    display: block;
    font-size: 12px;
    color: #59636e;
    font-weight: 650;
    margin-bottom: 5px;
}

input, textarea, select {
    width: 100%;
    border: 1px solid #dce1e6;
    border-radius: 7px;
    padding: 9px 10px;
    font: 13px Arial, sans-serif;
    color: #20252b;
    background: #fff;
    outline: none;
}

input:focus, textarea:focus {
    border-color: #d99c51;
    box-shadow: 0 0 0 3px #e9ad6322;
}

textarea {
    resize: vertical;
    min-height: 65px;
}

.hint {
    font-size: 11px;
    color: #89919a;
    margin-top: 5px;
}

.checkrow {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    color: #5c6570;
}

.checkrow input {
    width: auto;
}

.logo-row {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo-preview {
    width: 58px;
    height: 58px;
    border: 1px dashed #ccd2d8;
    border-radius: 8px;
    display: grid;
    place-items: center;
    overflow: hidden;
    color: #9aa2aa;
    font-size: 11px;
    text-align: center;
}

.logo-preview img {
    width: 100%;
    height: 100%;
    object-fit: contain;
}

.items-editor {
    display: grid;
    gap: 10px;
}

.item-edit {
    border: 1px solid #e4e8ec;
    border-radius: 9px;
    padding: 10px;
}

.item-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
    font-weight: 700;
    font-size: 12px;
}

.item-fields {
    display: grid;
    grid-template-columns: 1fr 75px 105px;
    gap: 8px;
}

.item-fields textarea {
    grid-column: 1/-1;
    min-height: 48px;
}

.preview-wrap {
    padding: 24px;
    overflow: auto;
}

.paper {
    background: #fff;
    width: 100%;
    max-width: 850px;
    min-height: 1050px;
    margin: 0 auto;
    padding: 58px 62px;
    box-shadow: 0 3px 22px #1c2b3a12;
    color: #222;
    font-family: Arial, sans-serif;
}

.invoice-head {
    display: flex;
    justify-content: space-between;
    gap: 24px;
    align-items: flex-start;
}

.company {
    display: flex;
    gap: 15px;
    align-items: flex-start;
}

.company-logo {
    width: 58px;
    height: 58px;
    object-fit: contain;
}

.company-name {
    font-weight: 700;
    margin-bottom: 3px;
}

.company-info,
.invoice-meta {
    font-size: 11px;
    line-height: 1.55;
    color: #4e5358;
    white-space: pre-line;
}

.invoice-meta {
    text-align: right;
    min-width: 110px;
}

.accent-line {
    height: 5px;
    background: var(--accent);
    margin: 25px 0 32px;
}

.project-title {
    font-size: 27px;
    font-weight: 700;
    margin: 0 0 25px;
}

.info-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 13px;
    margin-bottom: 26px;
}

.info-card {
    border-top: 2px solid #e1e1e1;
    padding-top: 14px;
    font-size: 11px;
    min-height: 95px;
    white-space: pre-line;
    overflow-wrap: anywhere;
}

.info-card strong {
    display: block;
    font-size: 11px;
    margin-bottom: 5px;
}

.invoice-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 11px;
    margin-top: 8px;
}

.invoice-table th {
    text-align: left;
    padding: 11px 0;
    border-bottom: 1px solid #cfd2d5;
    color: #444;
}

.invoice-table th:not(:first-child),
.invoice-table td:not(:first-child) {
    text-align: right;
}

.invoice-table td {
    padding: 14px 0;
    border-bottom: 1px solid #e2e2e2;
    vertical-align: top;
}

.item-name {
    font-weight: 600;
}

.item-desc {
    color: #777;
    font-style: italic;
    white-space: pre-line;
    max-width: 380px;
    margin-top: 4px;
}

.subtotal {
    display: flex;
    justify-content: space-between;
    padding: 15px 0;
    border-bottom: 2px solid #ddd;
    font-size: 12px;
}

.total {
    display: flex;
    justify-content: space-between;
    padding: 14px 0 22px;
    font-size: 20px;
    font-weight: 700;
}

.payments {
    display: grid;
    gap: 8px;
    font-size: 11px;
}

.payment {
    display: flex;
    justify-content: space-between;
    gap: 12px;
}

.payment small {
    display: block;
    color: #777;
    margin-top: 2px;
}

.footer-note {
    margin-top: 28px;
    font-size: 10px;
    color: #777;
    white-space: pre-line;
}

@media(max-width:1000px) {
    .layout {
        grid-template-columns: 1fr;
    }

    .editor {
        max-height: none;
    }

    .paper {
        min-height: 900px;
    }
}

@media(max-width:620px) {
    .topbar {
        align-items: flex-start;
        flex-direction: column;
    }

    .layout {
        padding: 0 9px;
        margin: 10px auto;
    }

    .preview-wrap {
        padding: 10px;
    }

    .paper {
        padding: 28px 22px;
        min-width: 0;
    }

    .info-grid {
        grid-template-columns: 1fr 1fr;
    }

    .item-fields {
        grid-template-columns: 1fr 70px;
    }

    .item-fields input:last-of-type {
        grid-column: 1/-1;
    }

    .invoice-head {
        gap: 10px;
    }

    .invoice-meta {
        min-width: 80px;
    }

    .project-title {
        font-size: 23px;
    }
}

@media print {
    @page {
        size: letter;
        margin: 0.55in;
    }

    body {
        background: #fff !important;
    }

    .topbar,
    .editor-panel {
        display: none !important;
    }

    .layout {
        display: block;
        margin: 0;
        padding: 0;
        max-width: none;
    }

    .preview-panel {
        border: 0;
        box-shadow: none;
    }

    .preview-wrap {
        padding: 0;
        overflow: visible;
    }

    .paper {
        box-shadow: none;
        max-width: none;
        width: 100%;
        min-height: 0;
        padding: 0;
    }

    .accent-line {
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
        background: var(--accent) !important;
    }
}
</style>
</head>

<body>

<header class="topbar">

    <div class="brand">
        Invoice <span>Studio</span>
    </div>

    <div class="top-actions">

        <button class="secondary" id="saveSettings">
            Save business info
        </button>

        <button class="darkbtn" id="wordBtn">
            Download Word
        </button>

        <button class="primary" id="pdfBtn">
            Download PDF / Print
        </button>

    </div>

</header>

<main class="layout">

<section class="panel editor-panel">

    <div class="panel-head">
        Invoice editor
        <span style="font-size:11px;color:#89919a;font-weight:500">
            Changes update live
        </span>
    </div>

    <div class="editor">

        <!-- BUSINESS INFORMATION -->

        <div class="section">

            <h3>Business information · saved for next time</h3>

            <div class="logo-row">

                <div class="logo-preview" id="logoPreview">
                    Your logo
                </div>

                <div style="flex:1">

                    <div class="field">

                        <label>Upload company logo</label>

                        <input id="logoFile" type="file" accept="image/*">

                    </div>

                    <div class="hint">
                        Logo is stored in this browser with your business details.
                    </div>

                </div>

            </div>

            <div class="field" style="margin-top:12px">

                <label>Business name / slogan</label>

                <input id="businessName"
                value='Wall Arts Corp “Your wall, you story, our art.”'>

            </div>

            <div class="field">

                <label>Address</label>

                <textarea id="businessAddress">Silver Glen Dr
JACKSONVILLE, FL 32258 United States</textarea>

            </div>

            <div class="field">

                <label>Phone / email / website</label>

                <input id="businessContact" value="(904) 930-9220">

            </div>

            <label class="checkrow">

                <input type="checkbox" id="lockBusiness" checked>

                Keep business information fixed between invoices

            </label>

        </div>


        <!-- INVOICE DETAILS -->

        <div class="section">

            <h3>Invoice details</h3>

            <div class="grid2">

                <div class="field">

                    <label>Invoice number</label>

                    <input id="invoiceNumber" value="37">

                </div>

                <div class="field">

                    <label>Issue date</label>

                    <input id="issueDate" type="date" value="2026-10-26">

                </div>

            </div>

            <div class="field">

                <label>Project / invoice title</label>

                <input id="projectTitle" value="Project Nicolle">

            </div>

            <div class="grid2">

                <div class="field">

                    <label>PDF created / invoice date</label>

                    <input id="createdDate" type="date" value="2026-10-26">

                </div>

                <div class="field">

                    <label>Service date</label>

                    <input id="serviceDate" type="date" value="2026-11-14">

                </div>

            </div>

        </div>


        <!-- CUSTOMER -->

        <div class="section">

            <h3>Customer</h3>

            <div class="field">

                <label>Customer name</label>

                <input id="customerName" value="Nicolle Brown">

            </div>

            <div class="field">

                <label>Email</label>

                <input id="customerEmail" value="mtb1219@comcast.net">

            </div>

            <div class="field">

                <label>Phone</label>

                <input id="customerPhone" value="(904) 803-5079">

            </div>

            <div class="field">

                <label>Address</label>

                <textarea id="customerAddress">Jacksonville, FL 32258</textarea>

            </div>

        </div>


        <!-- ITEMS -->

        <div class="section">

            <h3>Items & services</h3>

            <div class="items-editor" id="itemsEditor"></div>

            <button class="darkbtn" id="addItem"
            style="margin-top:10px;width:100%">

                + Add item / service

            </button>

        </div>


        <!-- PAYMENTS -->

        <div class="section">

            <h3>Payment schedule</h3>

            <div class="grid2">

                <div class="field">

                    <label>Deposit due date</label>

                    <input id="depositDate" type="date" value="2026-11-09">

                </div>

                <div class="field">

                    <label>Deposit amount ($)</label>

                    <input id="depositAmount" type="number"
                    min="0" step=".01" value="2480">

                </div>

                <div class="field">

                    <label>Balance due date</label>

                    <input id="balanceDate" type="date" value="2026-11-19">

                </div>

                <div class="field">

                    <label>Balance amount ($)</label>

                    <input id="balanceAmount" type="number"
                    min="0" step=".01" placeholder="Auto-calculated">

                </div>

            </div>

            <div class="hint">
                Leave balance amount blank to calculate it automatically (total minus deposit).
            </div>

        </div>


        <!-- ADDITIONAL NOTE -->

        <div class="section">

            <h3>Additional note</h3>

            <textarea id="footerNote"
            placeholder="Optional thank-you message, payment instructions, or terms..."></textarea>

        </div>

        <button class="danger" id="clearInvoice" style="width:100%">
            Clear invoice fields
        </button>

    </div>

</section>


<!-- INVOICE PREVIEW -->

<section class="panel preview-panel">

    <div class="panel-head">

        Live invoice preview

        <span style="font-size:11px;color:#89919a;font-weight:500">
            Letter · Print-ready
        </span>

    </div>

    <div class="preview-wrap">

        <article class="paper" id="invoicePaper">

            <div class="invoice-head">

                <div class="company">

                    <img class="company-logo"
                    id="previewLogo" alt="" style="display:none">

                    <div>

                        <div class="company-name" id="pBusinessName"></div>

                        <div class="company-info" id="pBusinessAddress"></div>

                        <div class="company-info" id="pBusinessContact"></div>

                    </div>

                </div>

                <div class="invoice-meta">

                    <strong id="pInvoiceNumber"></strong>

                    <br><br>

                    <strong>Issue date</strong>

                    <br>

                    <span id="pIssueDate"></span>

                </div>

            </div>

            <div class="accent-line"></div>

            <h1 class="project-title" id="pProjectTitle"></h1>

            <div class="info-grid">

                <div class="info-card">

                    <strong>Customer</strong>

                    <span id="pCustomer"></span>

                </div>

                <div class="info-card">

                    <strong>Invoice Details</strong>

                    <span id="pDetails"></span>

                </div>

                <div class="info-card">

                    <strong>Deposit</strong>

                    <span id="pDeposit"></span>

                </div>

                <div class="info-card">

                    <strong>Balance</strong>

                    <span id="pBalance"></span>

                </div>

            </div>

            <table class="invoice-table">

                <thead>

                    <tr>

                        <th style="width:56%">Items</th>

                        <th>Quantity</th>

                        <th>Price</th>

                        <th>Amount</th>

                    </tr>

                </thead>

                <tbody id="pItems"></tbody>

            </table>

            <div class="subtotal">

                <span>Subtotal</span>

                <strong id="pSubtotal"></strong>

            </div>

            <div class="total">

                <span>Total Due</span>

                <span id="pTotal"></span>

            </div>

            <div class="payments">

                <div class="payment">

                    <div>

                        <strong>Deposit</strong>

                        <small id="pDepositStatus"></small>

                    </div>

                    <strong id="pDepositAmount"></strong>

                </div>

                <div class="payment">

                    <div>

                        <strong>Balance</strong>

                        <small id="pBalanceStatus"></small>

                    </div>

                    <strong id="pBalanceAmount"></strong>

                </div>

            </div>

            <div class="footer-note" id="pFooterNote"></div>

        </article>

    </div>

</section>

</main>


<script>

// ELEMENT SELECTOR

const $ = id => document.getElementById(id);


// INPUT FIELDS

const fields = [
    'businessName',
    'businessAddress',
    'businessContact',
    'invoiceNumber',
    'issueDate',
    'projectTitle',
    'createdDate',
    'serviceDate',
    'customerName',
    'customerEmail',
    'customerPhone',
    'customerAddress',
    'depositDate',
    'depositAmount',
    'balanceDate',
    'balanceAmount',
    'footerNote'
];


// LOGO

let logoData = '';


// DEFAULT ITEM

let items = [

    {
        name: 'Custom Amount',

        description: 'A media panel will be built into the living room wall, with built-in furniture installed and painted according to the sketch, featuring 4 drawers at the bottom. The shelves around the TV will be illuminated, and both the shelves and the top will have a varnish finish.',

        quantity: 1,

        price: 6200
    }

];


// FORMAT MONEY

const money = n =>

    new Intl.NumberFormat('en-US', {

        style: 'currency',

        currency: 'USD'

    }).format(Number(n) || 0);


// FORMAT DATE

const date = v => {

    if (!v) return '';

    const [y, m, d] = v.split('-');

    return new Date(+y, +m - 1, +d).toLocaleDateString('en-US', {

        month: 'long',

        day: 'numeric',

        year: 'numeric'

    });

};


// GET INPUT VALUE

const val = id => $(id).value;


// RENDER ITEMS

function renderItemEditor() {

    $('itemsEditor').innerHTML = '';

    items.forEach((it, i) => {

        const box = document.createElement('div');

        box.className = 'item-edit';

        box.innerHTML = `

            <div class="item-top">

                <span>Item ${i + 1}</span>

                <button class="danger"
                type="button"
                data-remove="${i}"
                style="padding:5px 8px">

                    Remove

                </button>

            </div>

            <div class="item-fields">

                <input data-i="${i}"
                data-k="name"
                placeholder="Item name"
                value="${esc(it.name)}">

                <input data-i="${i}"
                data-k="quantity"
                type="number"
                min="0"
                step="1"
                value="${it.quantity}">

                <input data-i="${i}"
                data-k="price"
                type="number"
                min="0"
                step=".01"
                value="${it.price}">

                <textarea data-i="${i}"
                data-k="description"
                placeholder="Description (optional)">${esc(it.description)}</textarea>

            </div>

        `;

        $('itemsEditor').appendChild(box);

    });

}


// ESCAPE HTML

function esc(s) {

    return String(s ?? '').replace(/[&<>"']/g, c => ({

        '&': '&amp;',

        '<': '&lt;',

        '>': '&gt;',

        '"': '&quot;',

        "'": '&#39;'

    }[c]));

}


// CALCULATE TOTAL

function total() {

    return items.reduce((s, x) =>

        s + (Number(x.quantity) || 0) * (Number(x.price) || 0),

        0

    );

}


// UPDATE INVOICE PREVIEW

function update() {

    const set = (id, text) => $(id).textContent = text;


    set('pBusinessName', val('businessName'));

    set('pBusinessAddress', val('businessAddress'));

    set('pBusinessContact', val('businessContact'));


    set('pInvoiceNumber', 'Invoice #' + val('invoiceNumber'));

    set('pIssueDate', date(val('issueDate')));

    set('pProjectTitle', val('projectTitle'));


    set('pCustomer', [

        val('customerName'),

        val('customerEmail'),

        val('customerPhone'),

        val('customerAddress')

    ].filter(Boolean).join('\n'));


    set('pDetails', [

        'PDF created ' + date(val('createdDate')),

        money(total()),

        'Service date ' + date(val('serviceDate'))

    ].filter(Boolean).join('\n'));


    const t = total();

    const dep = Number(val('depositAmount')) || 0;

    const bal = val('balanceAmount') === ''

        ? Math.max(0, t - dep)

        : Number(val('balanceAmount')) || 0;


    set('pDeposit',

        'Due ' + date(val('depositDate')) + '\n' + money(dep)

    );

    set('pBalance',

        'Due ' + date(val('balanceDate')) + '\n' + money(bal)

    );


    // ITEMS TABLE

    $('pItems').innerHTML = items.map(it => `

        <tr>

            <td>

                <div class="item-name">

                    ${esc(it.name || 'Item')}

                </div>

                ${it.description ? `

                    <div class="item-desc">

                        ${esc(it.description)}

                    </div>

                ` : ''}

            </td>

            <td>${Number(it.quantity) || 0}</td>

            <td>${money(it.price)}</td>

            <td>${money((Number(it.quantity) || 0) * (Number(it.price) || 0))}</td>

        </tr>

    `).join('');


    // TOTALS

    set('pSubtotal', money(t));

    set('pTotal', money(t));

    set('pDepositAmount', money(dep));

    set('pBalanceAmount', money(bal));


    set('pDepositStatus',

        (dep ? 'Unpaid · ' : '') + 'Due on ' + date(val('depositDate'))

    );

    set('pBalanceStatus',

        (bal ? 'Unpaid · ' : '') + 'Due on ' + date(val('balanceDate'))

    );


    set('pFooterNote', val('footerNote'));


    // LOGO PREVIEW

    const img = $('previewLogo');

    if (logoData) {

        img.src = logoData;

        img.style.display = 'block';

    } else {

        img.style.display = 'none';

    }

}


// LISTEN TO INPUT CHANGES

fields.forEach(id =>

    $(id).addEventListener('input', update)

);


// EDIT ITEMS

$('itemsEditor').addEventListener('input', e => {

    const i = e.target.dataset.i;

    const k = e.target.dataset.k;

    if (i !== undefined) {

        items[+i][k] =

            k === 'quantity' || k === 'price'

                ? Number(e.target.value)

                : e.target.value;

        update();

    }

});


// REMOVE ITEMS

$('itemsEditor').addEventListener('click', e => {

    const i = e.target.dataset.remove;

    if (i !== undefined) {

        items.splice(+i, 1);

        renderItemEditor();

        update();

    }

});


// ADD ITEM

$('addItem').onclick = () => {

    items.push({

        name: 'New item',

        description: '',

        quantity: 1,

        price: 0

    });

    renderItemEditor();

    update();

};


// UPLOAD LOGO

$('logoFile').addEventListener('change', e => {

    const f = e.target.files[0];

    if (!f) return;

    const r = new FileReader();

    r.onload = () => {

        logoData = r.result;

        $('logoPreview').innerHTML = `

            <img src="${logoData}" alt="Logo">

        `;

        update();

    };

    r.readAsDataURL(f);

});


// SAVE BUSINESS INFORMATION

$('saveSettings').onclick = () => {

    const settings = {};

    [

        'businessName',

        'businessAddress',

        'businessContact',

        'lockBusiness'

    ].forEach(id => {

        settings[id] = $(id).type === 'checkbox'

            ? $(id).checked

            : val(id);

    });

    settings.logoData = logoData;

    localStorage.setItem(

        'invoiceStudioBusiness',

        JSON.stringify(settings)

    );

    alert('Business information saved in this browser.');

};


// LOAD SAVED BUSINESS INFORMATION

function loadSettings() {

    try {

        const s = JSON.parse(

            localStorage.getItem('invoiceStudioBusiness') || 'null'

        );

        if (!s) return;

        [

            'businessName',

            'businessAddress',

            'businessContact'

        ].forEach(id => {

            if (s[id] !== undefined) {

                $(id).value = s[id];

            }

        });

        if (s.lockBusiness !== undefined) {

            $('lockBusiness').checked = s.lockBusiness;

        }

        logoData = s.logoData || '';

        if (logoData) {

            $('logoPreview').innerHTML = `

                <img src="${logoData}" alt="Logo">

            `;

        }

    } catch (e) {}

}


// DOWNLOAD PDF

$('pdfBtn').onclick = () => {

    window.print();

};


// DOWNLOAD WORD

$('wordBtn').onclick = () => {

    const content = $('invoicePaper').outerHTML;

    const styles = `

        <style>

        body {

            font-family: Arial;

            color: #222;

        }

        .invoice-head {

            display: flex;

            justify-content: space-between;

        }

        .company {

            display: flex;

            gap: 15px;

        }

        .company-logo {

            width: 58px;

            height: 58px;

            object-fit: contain;

        }

        .company-info {

            font-size: 11px;

            white-space: pre-line;

        }

        .invoice-meta {

            text-align: right;

            font-size: 11px;

        }

        .accent-line {

            height: 5px;

            background: #e9ad63;

            margin: 25px 0 32px;

        }

        .project-title {

            font-size: 27px;

        }

        .info-grid {

            display: grid;

            grid-template-columns: repeat(4,1fr);

            gap: 13px;

            margin-bottom: 26px;

        }

        .info-card {

            border-top: 2px solid #ddd;

            padding-top: 14px;

            font-size: 11px;

            white-space: pre-line;

        }

        .info-card strong {

            display: block;

        }

        .invoice-table {

            width: 100%;

            border-collapse: collapse;

            font-size: 11px;

        }

        .invoice-table th,

        .invoice-table td {

            padding: 12px 4px;

            border-bottom: 1px solid #ddd;

            text-align: right;

        }

        .invoice-table th:first-child,

        .invoice-table td:first-child {

            text-align: left;

        }

        .item-desc {

            font-style: italic;

            color: #777;

            white-space: pre-line;

        }

        .subtotal,

        .total,

        .payment {

            display: flex;

            justify-content: space-between;

            padding: 12px 0;

        }

        .total {

            font-size: 20px;

            font-weight: bold;

        }

        .payments {

            font-size: 11px;

        }

        .payments small {

            display: block;

            color: #777;

        }

        .footer-note {

            white-space: pre-line;

            margin-top: 25px;

        }

        </style>

    `;


    const doc = `

        <!DOCTYPE html>

        <html>

        <head>

            <meta charset="utf-8">

            ${styles}

        </head>

        <body>

            ${content}

        </body>

        </html>

    `;


    const blob = new Blob(

        ['\ufeff', doc],

        { type: 'application/msword' }

    );

    const a = document.createElement('a');

    a.href = URL.createObjectURL(blob);

    a.download = `Invoice-${val('invoiceNumber') || 'draft'}.doc`;

    a.click();

    URL.revokeObjectURL(a.href);

};


// CLEAR INVOICE

$('clearInvoice').onclick = () => {

    if (!confirm(

        'Clear customer, invoice, item and payment details? Your saved business information will remain.'

    )) return;


    [

        'invoiceNumber',

        'projectTitle',

        'customerName',

        'customerEmail',

        'customerPhone',

        'customerAddress',

        'createdDate',

        'serviceDate',

        'issueDate',

        'depositDate',

        'depositAmount',

        'balanceDate',

        'balanceAmount',

        'footerNote'

    ].forEach(id => {

        $(id).value = '';

    });


    items = [

        {

            name: '',

            description: '',

            quantity: 1,

            price: 0

        }

    ];

    renderItemEditor();

    update();

};


// INITIALIZE APP

loadSettings();

renderItemEditor();

update();

</script>

</body>
</html>
