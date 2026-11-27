# ALM425

Aquí se puede [(ver documento)](https://docs.google.com/document/d/1K2sLDGdLyoJL6YlkdubK0G14JKfZ-8Sq/edit) para tener un poco más de contexto.

### Estructura HTML / CSS

```html
<span class="cpp-logo" role="img" aria-label="Club Plan Premium">
  <span class="cpp-logo__club" aria-hidden="true">Club</span>
  <span class="cpp-logo__resto" aria-hidden="true">Plan <strong>Premium</strong></span>
</span>
```

```css
.cpp-logo {
  --cpp-azul: #0f5e9c;
  --cpp-gris: #737a80;
  display: inline-flex;
  align-items: stretch;
  border: 0.06em solid var(--cpp-azul);
  font-family: var(--font-family-sans-serif, Figtree, sans-serif);
  font-size: 48px; /* cambia solo esto para escalar el logo completo */
  line-height: 1;
  letter-spacing: -0.02em;
  margin-bottom: 16px;
}
.cpp-logo__club {
  background: var(--cpp-azul);
  color: #fff;
  font-weight: 800;
  padding: 0.18em 0.3em 0.22em;
}
.cpp-logo__resto {
  color: var(--cpp-gris);
  font-weight: 400;
  padding: 0.18em 0.35em 0.22em 0.3em;
  white-space: nowrap;
}
.cpp-logo__resto strong {
  font-weight: 700;
}
```

### Demostración

<img src="./assets/ALM425-inyectado.png" alt="Logo inyectado en el HTML">

_La demostración puede diferir con el elemento real en Figma, pues la imagen en Figma usa una tipografia diferente a la que se usa en el HTML._

---

# ALM426

Aquí se puede [(ver documento)](https://docs.google.com/document/d/16-dkhTE1tk-YevtiCjk2izzVUi5yZ6aY/edit) para tener un poco más de contexto.

### Cambios en el CSS actual

```css
.pbloque--oscuro {
  background: #ffffff;
  max-width: 1160px;
  display: flex;
  flex-wrap: wrap;
  gap: 70px;
  margin: 30px auto;
  position: relative;
}

.pbloque--oscuro .pbloque__texto {
  box-sizing: border-box;
  background: linear-gradient(270deg, #003d53 10.5%, #2c5367 60%);
  border-radius: 0 55px 114px 0;
  padding: 20px 0;
  max-width: 530px;
}

.pbloque--oscuro .pbloque__texto::before {
  content: "";
  position: absolute;
  display: block;
  width: 100%;
  height: 100%;
  background: #2c5367;
  left: 0;
  top: 0;
  transform: translateX(-100%);
}

@media (max-width: 1200px) {
  .pbloque--oscuro {
    margin: 0;
    width: 100%;
  }
  .pbloque--oscuro .pbloque__texto {
    padding: 32px 24px;
    border-radius: 0 32px 32px 0;
  }

  .pbloque--oscuro .pbloque__texto::before {
    content: none;
  }
}
```

### Demostración

<img src="./assets/ALM426-inyectado-01.png" alt="mobile">
<img src="./assets/ALM426-inyectado-02.png" alt="desktop">

---

# ALM462

Aquí se puede [(ver documento)](https://docs.google.com/document/d/1U3XAjn0HIVCgEjoEFwv82sN4CiWpfbxj/edit?pli=1) para tener un poco más de contexto.

### HTML Actual

```html
<!-- Se debe agregar la clase "club-premium"-->
<div class="pbloque__texto club-premium">
  <h2 class="pbloque__titulo">Club Plan Premium</h2>
  <div class="pbloque__descripcion">
    <p>Accede a <strong>descuentos exclusivos con marcas aliadas</strong> gracias a tu Plan Premium. Solo necesitas presentar tu certificación vigente del plan (no mayor a 30 días).</p>
  </div>
  <a class="pbloque__boton" href="/club-plan-premium">
    <span>Ver descuentos</span>
  </a>
</div>
```

### Cambios en el CSS actual

```css
/* Al bloque con class="pbloque__texto" hay que agregarle la clase "club-premium" para que este cambio aplique solo a este bloque. */
.pbloque__texto.club-premium {
  text-align: center;
}

@media (min-width: 1100px) {
  .pbloque__texto.club-premium {
    text-align: left;
  }
}
```

### Demostración

<img src="./assets/ALM462-inyectado.png" alt="mobile">
