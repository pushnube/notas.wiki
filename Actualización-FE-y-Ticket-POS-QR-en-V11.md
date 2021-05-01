### Actualizar todos los módulos del repositorio:

odoo-argentina-11.0

### Agregar el módulo:

l10n_ar_fe_qr-11

### Actualizar y por último modificar el .env

Agregar DBFILTER=nombre_base_datos

Agregar en Parámetros del Sistema la siguiente sentencia

`web.base.url.freeze Valor True`

web.base.url debe ser igual a http://localhost:8069

Listo.

### Posibles Errores:

Imagen no encontrada en la vista de facturas:
> No se estableció el parámetro "web.base.url.freeze"


***
### Actualización QR Ticket POS

Actualizar Módulo "l10n_ar_pos_einvoice_ticket"

### Posibles Errores:
> No se imprime el QR. La imagen excede 255px
Esto depende directamente de traer el QR más chico desde el módulo:
l10n_ar_afipws_fe

en el archivo invoice.py asegurarse de traer el QR con:


`@api.model
    def _make_image_QR(self, qr_code):
        """ Generate the required QR code """
        image = False
        if qr_code:
            qr_obj = qrcode.QRCode(version=4, box_size=3, border=1)
            output = BytesIO()
            qr_obj.add_data(qr_code)
            qr_obj.make(fit=True)
            qr_img = qr_obj.make_image()
            qr_img.save(output)
            image = base64.b64encode(output.getvalue())
        return image`

_### agregar version=4, box_size=3, border=1_

