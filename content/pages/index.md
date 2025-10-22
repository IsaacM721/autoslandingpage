---
title: MotoresRD - Plataforma para Dealers Dominicanos
slug: /
sections:
  - type: GenericSection
    title:
      text: MOTORES RD
      color: text-dark
      type: TitleBlock
      styles:
        self:
          textAlign: center
    subtitle: La Plataforma del Futuro para Dealers Dominicanos
    text: >
      Únete a la revolución digital del mercado automotriz dominicano. 
      Conecta con miles de compradores y lleva tu negocio al siguiente nivel.
    media:
      fields:
        - name: nombre_completo
          label: Nombre Completo
          hideLabel: false
          placeholder: Tu nombre completo
          isRequired: true
          width: full
          type: TextFormControl
        - name: email
          label: Email
          hideLabel: false
          placeholder: tu@email.com
          isRequired: true
          width: full
          type: EmailFormControl
        - name: telefono
          label: Teléfono
          hideLabel: false
          placeholder: (809) 000-0000
          isRequired: true
          width: full
          type: TextFormControl
        - name: busca_vender
          label: ¿Quieres Vender?
          hideLabel: false
          defaultValue: Selecciona una opción
          isRequired: true
          width: full
          options:
            - Sí
            - 'No'
          type: SelectFormControl
      elementId: dealer-signup-form
      styles:
        self:
          padding:
            - pt-8
            - pb-8
            - pl-8
            - pr-8
          borderColor: border-dark
          borderStyle: solid
          borderWidth: 2
          borderRadius: large
      type: FormBlock
      submitButton:
        type: SubmitButtonFormControl
        label: Unirse Ahora
        showIcon: true
        icon: arrowRight
        iconPosition: right
        style: primary
        elementId: submit-btn
    badge:
      label: ACCESO EXCLUSIVO
      color: text-primary
      type: Badge
    colors: bg-dark-fg-light
    styles:
      self:
        flexDirection: col
        justifyContent: center
        alignItems: center
        padding:
          - pt-20
          - pl-8
          - pb-20
          - pr-8
      subtitle:
        textAlign: center
    elementId: hero-section
seo:
  metaTitle: MotoresRD - Plataforma para Dealers Dominicanos
  metaDescription: Únete a la plataforma digital más avanzada para dealers automotrices en República Dominicana.
  type: Seo
type: PageLayout
---
