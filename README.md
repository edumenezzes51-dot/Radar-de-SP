<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Localização - RadarSp Ofertas</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .container {
            background: white;
            border-radius: 25px;
            padding: 30px;
            max-width: 500px;
            width: 100%;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            text-align: center;
        }
        h1 {
            color: #333;
            margin-bottom: 10px;
            font-size: 24px;
        }
        .subtitle {
            color: #666;
            margin-bottom: 30px;
            font-size: 14px;
        }
        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 18px;
            border-radius: 50px;
            cursor: pointer;
            width: 100%;
            margin-bottom: 20px;
            transition: transform 0.2s;
        }
        .btn:active {
            transform: scale(0.98);
        }
        .info-card {
            background: #f5f5f5;
            border-radius: 15px;
            padding: 20px;
            margin-top: 20px;
            text-align: left;
            display: none;
        }
        .info-card.show {
            display: block;
        }
        .info-row {
            margin-bottom: 12px;
            font-size: 14px;
            word-break: break-all;
        }
        .label {
            font-weight: bold;
            color: #555;
        }
        .value {
            color: #333;
            margin-top: 5px;
            font-family: monospace;
        }
        .status {
            padding: 10px;
            border-radius: 10px;
            margin-bottom: 20px;
            font-size: 14px;
        }
        .status.waiting {
            background: #fff3cd;
            color: #856404;
        }
        .status.success {
            background: #d4edda;
            color: #155724;
        }
        .status.error {
            background: #f8d7da;
            color: #721c24;
        }
        .coordinates {
            background: #e8e8e8;
            padding: 12px;
            border-radius: 12px;
            font-family: monospace;
            font-size: 16px;
            text-align: center;
            margin-top: 15px;
        }
        footer {
            margin-top: 20px;
            font-size: 11px;
            color: #999;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>📍 RadarSp Ofertas</h1>
        <div class="subtitle">Ative sua localização para ver ofertas próximas</div>

        <div id="status" class="status waiting">⏳ Aguardando permissão...</div>

        <button id="getLocationBtn" class="btn">📍 Permitir Localização</button>

        <div id="infoCard" class="info-card">
            <div class="info-row">
                <div class="label">🗺️ Latitude:</div>
                <div class="value" id="lat">---</div>
            </div>
            <div class="info-row">
                <div class="label">🗺️ Longitude:</div>
                <div class="value" id="lng">---</div>
            </div>
            <div class="info-row">
                <div class="label">🎯 Precisão:</div>
                <div class="value" id="accuracy">---</div>
            </div>
            <div class="coordinates" id="coordFull">Nenhuma coordenada obtida</div>
        </div>
        <footer>Toque no botão e permita o acesso à localização</footer>
    </div>

    <script>
        // Elementos da tela
        const statusDiv = document.getElementById('status');
        const infoCard = document.getElementById('infoCard');
        const latSpan = document.getElementById('lat');
        const lngSpan = document.getElementById('lng');
        const accuracySpan = document.getElementById('accuracy');
        const coordFullDiv = document.getElementById('coordFull');
        const getLocationBtn = document.getElementById('getLocationBtn');

        // Função para atualizar a interface com a localização
        function updateLocation(position) {
            const latitude = position.coords.latitude;
            const longitude = position.coords.longitude;
            const accuracy = position.coords.accuracy;

            // Atualiza os campos
            latSpan.textContent = latitude.toFixed(6);
            lngSpan.textContent = longitude.toFixed(6);
            accuracySpan.textContent = Math.round(accuracy) + ' metros';
            coordFullDiv.textContent = `📍 ${latitude.toFixed(6)}, ${longitude.toFixed(6)}`;

            // Mostra o card de informações
            infoCard.classList.add('show');

            // Atualiza status
            statusDiv.className = 'status success';
            statusDiv.innerHTML = '✅ Localização obtida com sucesso!';

            // --- COMUNICAÇÃO COM O KODULAR ---
            // Envia os dados para o Kodular via JavaScript Bridge
            if (window.AppInventor) {
                // Kodular WebView
                window.AppInventor.setWebViewString(JSON.stringify({
                    latitude: latitude,
                    longitude: longitude,
                    accuracy: accuracy,
                    status: 'success'
                }));
            } else if (window.parent && window.parent.AppInventor) {
                window.parent.AppInventor.setWebViewString(JSON.stringify({
                    latitude: latitude,
                    longitude: longitude,
                    accuracy: accuracy,
                    status: 'success'
                }));
            } else {
                // Fallback: tenta usar o prompt (funciona em alguns casos)
                console.log('Localização capturada:', latitude, longitude);
            }
        }

        // Função de erro
        function handleError(error) {
            let errorMessage = '';
            switch(error.code) {
                case error.PERMISSION_DENIED:
                    errorMessage = '❌ Permissão negada. Clique no botão e permita o acesso.';
                    break;
                case error.POSITION_UNAVAILABLE:
                    errorMessage = '❌ Localização indisponível. Verifique se o GPS está ativo.';
                    break;
                case error.TIMEOUT:
                    errorMessage = '⏰ Tempo esgotado. Tente novamente em local aberto.';
                    break;
                default:
                    errorMessage = '❌ Erro desconhecido. Tente novamente.';
            }
            
            statusDiv.className = 'status error';
            statusDiv.innerHTML = errorMessage;
            
            // Comunica erro para o Kodular
            if (window.AppInventor) {
                window.AppInventor.setWebViewString(JSON.stringify({
                    status: 'error',
                    message: errorMessage
                }));
            } else if (window.parent && window.parent.AppInventor) {
                window.parent.AppInventor.setWebViewString(JSON.stringify({
                    status: 'error',
                    message: errorMessage
                }));
            }
        }

        // Função principal para obter localização
        function getLocation() {
            statusDiv.className = 'status waiting';
            statusDiv.innerHTML = '⏳ Solicitando permissão de localização...';
            
            if (!navigator.geolocation) {
                statusDiv.className = 'status error';
                statusDiv.innerHTML = '❌ Seu navegador/não suporta geolocalização.';
                return;
            }

            // Opções de alta precisão
            const options = {
                enableHighAccuracy: true,  // Usa GPS
                timeout: 15000,            // 15 segundos
                maximumAge: 0              // Não usa cache
            };

            navigator.geolocation.getCurrentPosition(updateLocation, handleError, options);
        }

        // Evento do botão
        getLocationBtn.addEventListener('click', getLocation);

        // Tenta obter a localização automaticamente ao carregar a página (opcional)
        // Para não ser invasivo, deixamos o usuário clicar no botão
        // Se quiser automático, descomente a linha abaixo:
        // window.addEventListener('load', getLocation);
    </script>
</body>
</html>
