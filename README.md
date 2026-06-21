# uxconsultant.be — UX-consultant (dienstensite, HOOFDdomein)

Een echte dienstenpagina over UX-consultancy: wat het is, diensten, FAQ en contact.
Bevat Service- en FAQ-structured-data (kan rich results opleveren) en vermeldt jou natuurlijk
als de consultant achter de dienst. Dit is het HOOFDdomein (al opgezet in Vercel).

## Inhoud
`index.html`, `robots.txt`, `sitemap.xml`, `CNAME`, `.nojekyll`, `vercel.json`

## Deployen (GitHub → Vercel)
1. Push de inhoud van deze map naar de repo die aan `uxconsultant.be` hangt.
2. Vercel bouwt en serveert automatisch; HTTPS gaat vanzelf.
   (Het `CNAME`-bestand is voor GitHub Pages; op Vercel stel je het domein in de UI in — het stoort niet.)

## Het zusterdomein wijst hierheen
`ux-consultant.be` (mét streepje) stuurt met een 301 naar dit domein — zie de map
`ux-consultant-be-redirect`. Zo bundel je alle waarde hier in plaats van twee duplicaten te maken.

## SEO na deploy
- Maak een Search Console-property voor `uxconsultant.be` en dien `sitemap.xml` in.
- "UX consultant" is een competitieve term; verwacht hier niet meteen top-posities. De site draagt
  vooral bij aan je naamszoekresultaten en groeit mee naarmate je content/links toevoegt.
