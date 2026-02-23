local function CarregarURL(url, tentativas)
    tentativas = tentativas or 2

    local function httpSeguro(u)
        local sucesso, resposta = pcall(function()
            return game:HttpGet(u)
        end)
        return sucesso and resposta or nil
    end

    local function carregarSeguro(texto)
        if not texto then return nil end

        local sucesso, funcao = pcall(function()
            local loader = loadstring or load
            return loader(texto)
        end)

        return sucesso and funcao or nil
    end

    --// Tentar carregar
    local codigoFonte = httpSeguro(url)
    local funcao = carregarSeguro(codigoFonte)

    if funcao then
        task.spawn(funcao)
        return true
    end

    --// Tentar novamente se falhar
    if tentativas > 0 then
        task.wait(0.25)
        return CarregarURL(url, tentativas - 1)
    end

    warn("[Carregador] Falha ao carregar:", url)
    return false
end


--// Classe Carregador
local Carregador = {}
Carregador.__index = Carregador

function Carregador.novo()
    return setmetatable({Jogos = {}}, Carregador)
end

function Carregador:Adicionar(nome, idsDoJogo, urlsDosScripts)
    self.Jogos[nome] = {IDs = idsDoJogo, Scripts = urlsDosScripts}
end

function Carregador:Obter(gameId)
    for nome, dados in next, self.Jogos do
        if table.find(dados.IDs, gameId) then
            return nome, dados.Scripts
        end
    end
end

function Carregador:Executar(mostrarNotificacao)
    local nome, scripts = self:Obter(game.GameId)
    if not scripts then
        warn("[Carregador] Nenhum jogo corresponde ao GameId atual")
        return
    end

    getgenv().Jogo = "BF"

    if mostrarNotificacao then
        pcall(function()
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Carregador",
                Text = "Carregando " .. nome .. "\n(Atualizando algo...)",
                Icon = "rbxassetid://9709149431",
                Duration = 30
            })
        end)
    end

    for _, url in ipairs(scripts) do
        local sucesso = CarregarURL(url, 3)
        if not sucesso then
            warn("[Carregador] Não foi possível carregar:", url)
        end
    end
end

--// Inicializar
local L = Carregador.novo()

L:Adicionar("+1 Speed vs Tsunami",
    {111016361396494},
    {"https://raw.githubusercontent.com/mg6410151-beep/-1-Velocidade-vs-Tsunami-/refs/heads/main/TsunamiGR.txt"}
)

L:Adicionar("Grow A Garden",
    {7436755782},
    {"https://raw.githubusercontent.com/UserDevEthical/Loadstring/main/Loader.lua"}
)

L:Adicionar("99 Nights in the Forest",
    {7326934954},
    {"https://raw.githubusercontent.com/mg6410151-beep/-1-Velocidade-vs-Tsunami-/refs/heads/main/TsunamiGR.txt"} -- SÓ ADICIONEI HTTPS:// AQUI
)

L:Executar(true) -- true ou false (só muda a notificação)
