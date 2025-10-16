# Scrip-pour-telecharger-Google-drive-protege
Ce code permet de telecharger des fichiers drive proteges

const policy = window.trustedTypes?.createPolicy('default', {
  createScriptURL: (url) => url
});

/* charge jsPDF (idéalement 2.x UMD) avec TT; fallback 1.3.2 possible */
const script = document.createElement('script');
script.src = policy
  ? policy.createScriptURL('https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js')
  : 'https://cdn.jsdelivr.net/npm/jspdf@2.5.1/dist/jspdf.umd.min.js';

script.onload = async function () {
  // Compat: jsPDF 2.x (UMD) ou 1.x (global)
  const PDFCtor = (window.jspdf && window.jspdf.jsPDF) || window.jsPDF;
  if (!PDFCtor) {
    console.error('jsPDF introuvable après chargement.');
    return;
  }

  // --- paramètres "qualité" ---
  const PAGE = { widthMM: 210, heightMM: 297 };     // A4
  const MARGINS_MM = 10;                             // marges
  const TARGET_DPI = 300;                            // but d'impression
  const JPEG_QUALITY = 0.92;                         // 0.8—0.95 conseillé
  const MAX_CANVAS_SIDE = 4096;                      // garde-fou mémoire

  // utilitaires
  const mmToPx = (mm, dpi) => Math.round((mm / 25.4) * dpi);
  const fitRect = (w, h, maxW, maxH) => {
    const s = Math.min(maxW / w, maxH / h);
    return { w: Math.round(w * s), h: Math.round(h * s), s };
  };

  const ensureLoaded = (img) =>
    img.decode ? img.decode().catch(() => {}) : Promise.resolve();

  // collecte les <img> en blob:
  const imgs = Array.from(document.images).filter(i => /^blob:/i.test(i.src));
  if (imgs.length === 0) {
    console.warn('Aucune image blob: trouvée.');
    return;
  }

  // doc compressée
  const pdf = new PDFCtor({
    unit: 'mm',
    format: 'a4',
    compress: true,
    putOnlyUsedFonts: true
  });

  // (optionnel) métadonnées PDF
  if (pdf.setProperties) {
    pdf.setProperties({
      title: 'download',
      subject: 'Images exportées',
      creator: 'jsPDF'
    });
  }

  for (let idx = 0; idx < imgs.length; idx++) {
    const img = imgs[idx];
    await ensureLoaded(img);

    // dimensions source réelles
    const srcW = img.naturalWidth || img.width;
    const srcH = img.naturalHeight || img.height;

    // orientation page adaptée à l'image
    const landscape = srcW > srcH;
    if (idx === 0) {
      // première page déjà créée; si l’orientation ne convient pas, on recrée
      if (landscape) {
        // recrée en paysage
        pdf.deletePage(1);
        pdf.addPage([PAGE.widthMM, PAGE.heightMM], 'landscape');
      }
    } else {
      pdf.addPage([PAGE.widthMM, PAGE.heightMM], landscape ? 'landscape' : 'portrait');
    }

    // zone imprimable
    const pageW = landscape ? PAGE.heightMM : PAGE.widthMM;
    const pageH = landscape ? PAGE.widthMM : PAGE.heightMM;
    const innerW = pageW - 2 * MARGINS_MM;
    const innerH = pageH - 2 * MARGINS_MM;

    // pixels cibles pour ~300 DPI sur la zone imprimable
    const targetPxW = mmToPx(innerW, TARGET_DPI);
    const targetPxH = mmToPx(innerH, TARGET_DPI);

    // on ajuste l'image pour tenir dans la zone
    const { w: fitPxW, h: fitPxH } = fitRect(srcW, srcH, targetPxW, targetPxH);

    // contrôle mémoire: borne à MAX_CANVAS_SIDE
    const cap = (n) => Math.min(n, MAX_CANVAS_SIDE);
    const drawW = cap(fitPxW);
    const drawH = cap(fitPxH);

    // canvas haute résolution (prend en compte DPR sans le multiplier deux fois)
    const canvas = document.createElement('canvas');
    canvas.width = drawW;
    canvas.height = drawH;
    const ctx = canvas.getContext('2d', { alpha: false, desynchronized: true });
    ctx.imageSmoothingEnabled = true;
    ctx.imageSmoothingQuality = 'high';
    ctx.drawImage(img, 0, 0, drawW, drawH);

    // compression JPEG maîtrisée
    const dataUrl = canvas.toDataURL('image/jpeg', JPEG_QUALITY);

    // dimensions en mm dans le PDF (centrées)
    const drawMM = fitRect(drawW, drawH, targetPxW, targetPxH);
    const wMM = drawMM.s * innerW; // proportionnel à la zone
    const hMM = drawMM.s * innerH;
    const x = (pageW - wMM) / 2;
    const y = (pageH - hMM) / 2;

    // ajout image
    pdf.addImage(dataUrl, 'JPEG', x, y, wMM, hMM, undefined, 'FAST');
  }

  pdf.save('download.pdf');
};

document.body.appendChild(script);
