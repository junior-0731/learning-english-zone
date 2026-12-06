## Resumen
<!-- Qué cambia y por qué, en 2-4 líneas. -->

Closes #

## Tipo
- [ ] feat · [ ] fix · [ ] docs · [ ] test · [ ] refactor · [ ] chore · [ ] ci · [ ] data

## Cómo probarlo
1.
2.

## Evidencia
<!-- Salida de pruebas, capturas de pantalla, reporte de evals (si toca IA). -->

## Riesgos y decisiones
<!-- Decisiones L2 tomadas, supuestos, impacto en datos o migraciones. -->

## Checklist de la Definición de Hecho
- [ ] Cada escenario Gherkin del issue tiene prueba y pasa
- [ ] Cobertura ≥ 80 % en el dominio tocado
- [ ] Lint, formato y tipos limpios; CI en verde
- [ ] Reglas de negocio (RN) respetadas; prueba de aislamiento si hay datos de usuario
- [ ] UI con tokens del sistema de diseño, fiel a Figma y accesible (teclado, foco, contraste, no solo color)
- [ ] IA: prompt versionado, salida validada, eval con reporte (si aplica)
- [ ] Migraciones reversibles y `.env.example` actualizado (si aplica)
- [ ] Documentación actualizada (README, `docs/`, ADR, `AGENTS.md` si cambió una convención)
- [ ] Sin secretos, logs de depuración ni cambios fuera de alcance
- [ ] Auto-revisión del diff completo hecha
