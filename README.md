# ISS Solved Papers

A Quarto book of fully worked solutions to the Indian Statistical Service (ISS)
examination papers, for postgraduate students of Agricultural Statistics.

Authors: Dr Pratheesh P. Gopinath, Shilpa S. Nair and Neethu S. Kumar,
Department of Agricultural Statistics, College of Agriculture, Vellayani,
Kerala Agricultural University. Published in MeLON. Licensed under CC BY-NC-ND 4.0.

## Building the book

Requirements: R (with `knitr`, `rmarkdown`) and Quarto.

```
quarto render
```

The site is written to `docs/ba3253876aed6bc22d4a6ff53d8406c6ad864195ed144ab5c87621b6c233b548baeae6956df346ec8c17f5ea10f35ee3cbc514797ed7ddd3145464e2a0bab413/`
(that folder name is the SHA-512 hash of the access password).

## Password protection

The book is served behind a password gate:

- `docs/index.html` is the password prompt. It hashes the entered password with
  SHA-512 (`docs/sha512.js`) and, if a folder of that name exists, loads the book
  from it. The password itself is never stored in the repository.
- `_quarto.yml` `output-dir` points at the hash folder, so `quarto render`
  writes the book straight into the protected location.

To change the password: compute the SHA-512 of the new password, rename the
`docs/<hash>` folder to the new hash, and update `output-dir` in `_quarto.yml`
to match (then re-render).

Serve with GitHub Pages from `main` / `docs`.
