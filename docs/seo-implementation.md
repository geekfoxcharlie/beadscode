# BeadsCode SEO Implementation Plan

This document turns the SEO audit into implementation-ready changes for the BeadsCode SvelteKit app. The public repository currently does not include the application source, so these changes are written as concrete route, metadata, schema, and QA requirements for the closed-source app.

## Priority 1: High-Intent Landing Pages

Create dedicated indexable landing pages for search intent that is currently only partially covered by the homepage.

| Route | Language | Primary keyword | Secondary keywords | Search intent | Priority |
| --- | --- | --- | --- | --- | --- |
| `/image-to-bead-pattern` | English | image to bead pattern | photo to perler bead pattern, convert image to fuse bead pattern | Upload a photo and convert it | High |
| `/perler-bead-pattern-maker` | English | perler bead pattern maker | free perler bead generator, online bead pattern maker | Find a tool | High |
| `/fuse-bead-pattern-generator` | English | fuse bead pattern generator | melty bead pattern maker, printable fuse bead pattern | Find a tool for fuse beads | High |
| `/pixel-art-pattern-maker` | English | pixel art pattern maker | bead sprite creator, pixel art to perler beads | Convert pixel art/sprites | Medium |
| `/pin-dou-tu-zhi-sheng-cheng-qi` | Chinese | 拼豆图纸生成器 | 免费拼豆图纸生成器, 在线拼豆工具 | Find a generator | High |
| `/tu-pian-zhuan-pin-dou-tu-zhi` | Chinese | 图片转拼豆图纸 | 照片转拼豆图纸, 图像转拼豆模板 | Upload image and convert | High |
| `/pin-dou-xiang-su-hua` | Chinese | 拼豆像素画 | 拼豆像素图, 豆豆拼图, 拼豆图案 | Make pixel-style bead art | Medium |
| `/pin-dou-jiao-cheng` | Chinese | 拼豆教程 | 拼豆新手教程, 拼豆熨烫教程, 拼豆排版教程 | Learn how to make bead art | Medium |
| `/pin-dou-pei-se` | Chinese | 拼豆配色 | 拼豆色卡, 拼豆色号, 拼豆品牌色板 | Match colors and brands | Medium |

Prefer ASCII slugs for reliability and sharing. Use the Chinese keywords in `<title>`, `<h1>`, copy, and anchor text.

## Metadata Templates

Use unique metadata per page. Keep titles around 50 to 60 characters where possible and descriptions around 140 to 160 characters.

### English Tool Page

```ts
export const metadata = {
  title: 'Free Perler Bead Pattern Maker from Images',
  description:
    'Convert photos into printable Perler and fuse bead patterns with color matching, bead counts, and shareable bead codes. Free online tool, no download required.',
  canonical: 'https://beadscode.com/image-to-bead-pattern',
  keywords: [
    'image to bead pattern',
    'perler bead pattern maker',
    'fuse bead pattern generator',
    'photo to perler bead pattern',
    'printable bead pattern'
  ]
};
```

### Chinese Tool Page

```ts
export const metadata = {
  title: '免费拼豆图纸生成器：图片转拼豆图纸',
  description:
    '上传图片，一键生成可打印拼豆图纸，支持自动配色、色号统计、模板导出与豆码分享。',
  canonical: 'https://beadscode.com/tu-pian-zhuan-pin-dou-tu-zhi',
  keywords: [
    '图片转拼豆图纸',
    '拼豆图纸生成器',
    '照片转拼豆图纸',
    '免费拼豆图纸生成器',
    '拼豆模板'
  ]
};
```

### Pixel Art Page

```ts
export const metadata = {
  title: 'Pixel Art Pattern Maker for Fuse Beads',
  description:
    'Turn pixel art, sprites, and icons into bead-ready grids with printable templates, color legends, and easy export.',
  canonical: 'https://beadscode.com/pixel-art-pattern-maker'
};
```

## Required Landing Page Content

Every tool landing page should include crawlable SSR content, not only interactive UI.

- One clear `<h1>` matching the primary keyword.
- A direct CTA to the editor, for example `Start creating` or `开始创作`.
- A short explanation of the workflow: upload image, choose size, match colors, export/share.
- Feature sections covering image conversion, color matching, bead count, printable export, and bead code sharing.
- At least one before/after visual example with descriptive `alt` text.
- FAQ section with `FAQPage` JSON-LD.
- Internal links to tutorials, gallery, editor, and related landing pages.

## Pattern Page SSR Requirements

Current live pattern pages expose metadata but initially render a loading state such as `正在验证豆码...`. Improve `/pattern/[code]` so crawlers and no-JS clients see meaningful content.

Render this server-side:

- `<h1>豆码 UBGEK6 的拼豆图纸</h1>` or `<h1>Bead Code UBGEK6 Pattern</h1>`.
- Author name and link to the user page.
- Bead code, dimensions, brand, created date, color count, and approximate bead count.
- Static preview image or generated PNG fallback, not only `<canvas>`.
- `alt` text such as `豆码 UBGEK6 拼豆图纸预览`.
- Links to `edit this pattern`, `make your own`, related public patterns, and relevant tutorial pages.

Example SSR body skeleton:

```svelte
<main>
  <nav aria-label="Breadcrumb">
    <a href="/">BeadsCode</a>
    <span>/</span>
    <span>Pattern {pattern.beadCode}</span>
  </nav>

  <article>
    <h1>豆码 {pattern.beadCode} 的拼豆图纸</h1>
    <p>作者：<a href={`/user/${pattern.authorId}`}>{pattern.authorName}</a></p>
    <img
      src={`/pattern/${pattern.beadCode}/preview.png`}
      alt={`豆码 ${pattern.beadCode} 拼豆图纸预览`}
      width={pattern.content.width}
      height={pattern.content.height}
    />
    <dl>
      <dt>尺寸</dt>
      <dd>{pattern.content.width} x {pattern.content.height}</dd>
      <dt>品牌</dt>
      <dd>{pattern.content.brand}</dd>
      <dt>豆码</dt>
      <dd>{pattern.beadCode}</dd>
    </dl>
    <a href="/editor">制作我的拼豆图纸</a>
  </article>
</main>
```

## Structured Data

Add JSON-LD with SvelteKit `<svelte:head>`.

### SoftwareApplication

```svelte
<svelte:head>
  <script type="application/ld+json">
    {JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'SoftwareApplication',
      name: 'BeadsCode',
      applicationCategory: 'DesignApplication',
      operatingSystem: 'Web',
      url: 'https://beadscode.com',
      image: 'https://beadscode.com/og-image.png',
      description:
        'Free online bead pattern generator for converting photos into printable Perler and fuse bead patterns.',
      offers: {
        '@type': 'Offer',
        price: '0',
        priceCurrency: 'USD'
      }
    })}
  </script>
</svelte:head>
```

### FAQPage

```svelte
<svelte:head>
  <script type="application/ld+json">
    {JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'FAQPage',
      mainEntity: [
        {
          '@type': 'Question',
          name: 'Can I convert a photo into a bead pattern?',
          acceptedAnswer: {
            '@type': 'Answer',
            text: 'Yes. Upload a photo, choose a grid size, and BeadsCode converts it into a bead-ready pattern with color matching and sharing options.'
          }
        },
        {
          '@type': 'Question',
          name: '可以把图片转换成拼豆图纸吗？',
          acceptedAnswer: {
            '@type': 'Answer',
            text: '可以。上传图片后，BeadsCode 会自动生成拼豆图纸，并支持配色、色号统计、导出和豆码分享。'
          }
        }
      ]
    })}
  </script>
</svelte:head>
```

### Pattern ImageObject

```svelte
<svelte:head>
  <script type="application/ld+json">
    {JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'ImageObject',
      name: `Bead Code ${pattern.beadCode}`,
      contentUrl: `https://beadscode.com/pattern/${pattern.beadCode}/preview.png`,
      url: `https://beadscode.com/pattern/${pattern.beadCode}`,
      creator: {
        '@type': 'Person',
        name: pattern.authorName
      },
      width: pattern.content.width,
      height: pattern.content.height
    })}
  </script>
</svelte:head>
```

## FAQ Copy

Use these questions on the tool landing pages.

### English

- Can I convert a photo into a bead pattern?
- Is BeadsCode free?
- Can I export printable patterns?
- Does BeadsCode support Perler, Hama, Artkal, or other brands?
- How many beads will I need?
- How do I choose the best grid size?
- Can I share a pattern with a bead code?

### Chinese

- 什么是拼豆图纸生成器？
- 图片转拼豆图纸需要下载软件吗？
- 可以把照片转换成拼豆模板吗？
- 支持哪些拼豆品牌和色号？
- 如何知道需要多少颗拼豆？
- 可以保存和分享豆码吗？
- 新手适合选择多大的拼豆图纸？

## Sitemap And Robots

Keep `robots.txt` close to the current live behavior, but make sure all new landing pages are included in the sitemap.

Recommended `robots.txt`:

```txt
User-agent: *
Allow: /
Allow: /en/
Disallow: /api/
Disallow: /auth
Disallow: /en/auth
Disallow: /preview
Disallow: /en/preview

Sitemap: https://beadscode.com/sitemap.xml
```

For the sitemap:

- Include new SEO landing pages with priority `0.8` to `0.9`.
- Include `lastmod` on homepage, landing pages, tutorial pages, pattern pages, and user pages.
- Keep bidirectional `hreflang` entries for Chinese and English equivalents.
- Use one URL style consistently. Current live pages normalize subpage trailing slashes to no slash, so sitemap and canonicals should also use no slash.

## Internal Linking Rules

- Homepage should link to the top Chinese and English tool pages, editor, tutorial hub, and gallery/share pages.
- Tool pages should link to editor, tutorial pages, FAQ pages, public examples, and related language equivalents.
- Pattern pages should link to editor, author page, related patterns, and `图片转拼豆图纸` / `image-to-bead-pattern` pages.
- Tutorial pages should link back to the relevant generator page using descriptive anchors such as `图片转拼豆图纸工具` or `image to bead pattern maker`.

## QA Checklist

Run these checks before deployment:

```bash
curl -I -s https://beadscode.com
curl -I -s https://www.beadscode.com
curl -I -s https://beadscode.com/image-to-bead-pattern
curl -s https://beadscode.com/image-to-bead-pattern | rg 'application/ld\+json|<h1|canonical|hreflang|FAQPage|SoftwareApplication'
curl -s https://beadscode.com/pattern/UBGEK6 | rg '<h1|preview.png|ImageObject|UBGEK6|作者|author'
curl -s https://beadscode.com/sitemap.xml | rg 'image-to-bead-pattern|tu-pian-zhuan-pin-dou-tu-zhi|hreflang'
```

Acceptance criteria:

- Each indexable page has exactly one visible `<h1>`.
- Each indexable page has unique title, description, canonical, Open Graph title, and Open Graph description.
- Each bilingual pair has reciprocal `hreflang` links.
- Pattern pages render useful SSR content without waiting for client-side hydration.
- JSON-LD validates in Google Rich Results Test or Schema Markup Validator.
- Sitemap contains all indexable pages and no blocked/private pages.
