<script lang="ts">
  const width = 368;
  const stripHeight = 96;
  const gap = 8;
  const count = 4;
  const height = count * stripHeight + (count - 1) * gap;

  let strips = $state<string[]>([]);
  let joined = $state(true);
  let error = $state("");
  let selection = 0;

  async function preview(event: Event) {
    const file = (event.currentTarget as HTMLInputElement).files?.[0];
    const request = ++selection;
    strips = [];
    error = "";
    if (!file) return;

    const url = URL.createObjectURL(file);
    try {
      const image = new Image();
      image.src = url;
      await image.decode();
      if (request !== selection) return;

      const frame = document.createElement("canvas");
      frame.width = width;
      frame.height = height;
      const ctx = frame.getContext("2d")!;
      ctx.fillStyle = "white";
      ctx.fillRect(0, 0, width, height);
      const scale = Math.min(width / image.width, height / image.height);
      const w = image.width * scale;
      const h = image.height * scale;
      ctx.drawImage(image, (width - w) / 2, (height - h) / 2, w, h);

      const label = document.createElement("canvas");
      label.width = 400;
      label.height = 112;
      const paper = label.getContext("2d")!;
      strips = Array.from({ length: count }, (_, i) => {
        paper.fillStyle = "white";
        paper.fillRect(0, 0, label.width, label.height);
        paper.drawImage(frame, 0, i * (stripHeight + gap), width, stripHeight, 32, gap, width, stripHeight);
        return label.toDataURL();
      });
    } catch {
      if (request === selection) error = "無法讀取圖片，請改用 PNG 或 JPEG。";
    } finally {
      URL.revokeObjectURL(url);
    }
  }
</script>

<details data-bs-theme="dark" class="card p-3 mb-3">
  <summary class="fw-semibold">N1 四張拼貼預覽 · EW 14 × 50 mm</summary>
  <label class="form-label mt-3" for="strip-image">選擇圖片</label>
  <input id="strip-image" class="form-control" type="file" accept="image/*" onchange={preview} />
  <p class="form-text">建議 368 × 408 px。圖片會等比例置中，比例不同時以白色補邊。三道接縫各略過原圖 8 px。</p>
  {#if error}<p role="alert">{error}</p>{/if}
  {#if strips.length}
    <label class="mb-2"><input type="checkbox" bind:checked={joined} /> 拼接顯示（相鄰白邊重疊 1 mm）</label>
    <div class="labels" class:joined>
      {#each strips as strip, i (i)}
        <img src={strip} alt={`第 ${i + 1} 張貼紙（從上往下）`} />
      {/each}
    </div>
    <div class="d-flex flex-wrap gap-2 mt-3">
      {#each strips as strip, i (i)}
        <a class="btn btn-outline-light btn-sm" href={strip} download={`N1-${i + 1}.png`}>下載第 {i + 1} 張</a>
      {/each}
    </div>
  {/if}
</details>

<style>
  details { background-color: #21262d; color: #f1f4f8; color-scheme: dark; }
  .form-text { color: #c4cdd7; }
  .labels { width: min(100%, 400px); }
  .labels img { display: block; width: 100%; height: auto; }
  .labels img + img { margin-top: .75rem; }
  /* 8 pixels of paper overlap on a 400-pixel-wide label. */
  .labels.joined img + img { margin-top: -2%; }
</style>
