--[=[
 d888b  db    db d888888b      .d888b.      db      db    db  .d8b.  
88' Y8b 88    88   `88'        VP  `8D      88      88    88 d8' `8b 
88      88    88    88            odD'      88      88    88 88ooo88 
88  ooo 88    88    88          .88'        88      88    88 88~~~88 
88. ~8~ 88b  d88   .88.        j88.         88booo. 88b  d88 88   88    @uniquadev
 Y888P  ~Y8888P' Y888888P      888888D      Y88888P ~Y8888P' YP   YP  CONVERTER 

designed using localmaze gui creator
]=]

-- Instances: 17 | Scripts: 4 | Modules: 0 | Tags: 0
local LMG2L = {};

-- Players.paulotnl3.PlayerGui.ScreenGui
LMG2L["ScreenGui_1"] = Instance.new("ScreenGui", game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui"));
LMG2L["ScreenGui_1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;


-- Players.paulotnl3.PlayerGui.ScreenGui.😈
LMG2L["😈_2"] = Instance.new("TextButton", LMG2L["ScreenGui_1"]);
LMG2L["😈_2"]["BorderSizePixel"] = 0;
LMG2L["😈_2"]["TextSize"] = 40;
LMG2L["😈_2"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["😈_2"]["Size"] = UDim2.new(0.03394, 0, 0.06491, 0);
LMG2L["😈_2"]["Text"] = [[😈]];
LMG2L["😈_2"]["Name"] = [[😈]];
LMG2L["😈_2"]["Position"] = UDim2.new(0.61427, 0, -0.05727, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.😈.LocalScript
LMG2L["LocalScript_3"] = Instance.new("LocalScript", LMG2L["😈_2"]);



-- Players.paulotnl3.PlayerGui.ScreenGui.😈.UIAspectRatioConstraint
LMG2L["UIAspectRatioConstraint_4"] = Instance.new("UIAspectRatioConstraint", LMG2L["😈_2"]);
LMG2L["UIAspectRatioConstraint_4"]["AspectRatio"] = 1.17647;


-- Players.paulotnl3.PlayerGui.ScreenGui.LocalScript
LMG2L["LocalScript_5"] = Instance.new("LocalScript", LMG2L["ScreenGui_1"]);



-- Players.paulotnl3.PlayerGui.ScreenGui.executor
LMG2L["executor_6"] = Instance.new("Frame", LMG2L["ScreenGui_1"]);
LMG2L["executor_6"]["BorderSizePixel"] = 0;
LMG2L["executor_6"]["BackgroundColor3"] = Color3.fromRGB(255, 29, 29);
LMG2L["executor_6"]["Size"] = UDim2.new(0.39198, 0, 0.40854, 0);
LMG2L["executor_6"]["Position"] = UDim2.new(0.29696, 0, 0.21381, 0);
LMG2L["executor_6"]["BorderColor3"] = Color3.fromRGB(54, 21, 16);
LMG2L["executor_6"]["Name"] = [[executor]];


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.📎
LMG2L["📎_7"] = Instance.new("TextButton", LMG2L["executor_6"]);
LMG2L["📎_7"]["BorderSizePixel"] = 0;
LMG2L["📎_7"]["TextSize"] = 20;
LMG2L["📎_7"]["BackgroundColor3"] = Color3.fromRGB(163, 0, 0);
LMG2L["📎_7"]["Size"] = UDim2.new(0.09957, 0, 0.14953, 0);
LMG2L["📎_7"]["BorderColor3"] = Color3.fromRGB(8, 29, 5);
LMG2L["📎_7"]["Text"] = [[📎]];
LMG2L["📎_7"]["Name"] = [[📎]];
LMG2L["📎_7"]["Position"] = UDim2.new(0.03934, 0, 0.81739, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.📎.LocalScript
LMG2L["LocalScript_8"] = Instance.new("LocalScript", LMG2L["📎_7"]);



-- Players.paulotnl3.PlayerGui.ScreenGui.executor.script
LMG2L["script_9"] = Instance.new("TextBox", LMG2L["executor_6"]);
LMG2L["script_9"]["Name"] = [[script]];
LMG2L["script_9"]["BorderSizePixel"] = 0;
LMG2L["script_9"]["TextWrapped"] = true;
LMG2L["script_9"]["TextSize"] = 10;
LMG2L["script_9"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["script_9"]["ClearTextOnFocus"] = false;
LMG2L["script_9"]["Size"] = UDim2.new(0.60619, 0, 0.6087, 0);
LMG2L["script_9"]["Position"] = UDim2.new(0.0354, 0, 0.15652, 0);
LMG2L["script_9"]["Text"] = [[print("hello world")]];


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.execute
LMG2L["execute_a"] = Instance.new("TextButton", LMG2L["executor_6"]);
LMG2L["execute_a"]["BorderSizePixel"] = 0;
LMG2L["execute_a"]["BackgroundColor3"] = Color3.fromRGB(163, 0, 0);
LMG2L["execute_a"]["Size"] = UDim2.new(0.15487, 0, 0.14783, 0);
LMG2L["execute_a"]["BorderColor3"] = Color3.fromRGB(8, 29, 5);
LMG2L["execute_a"]["Text"] = [[execute]];
LMG2L["execute_a"]["Name"] = [[execute]];
LMG2L["execute_a"]["Position"] = UDim2.new(0.19027, 0, 0.81739, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.TextLabel
LMG2L["TextLabel_b"] = Instance.new("TextLabel", LMG2L["executor_6"]);
LMG2L["TextLabel_b"]["TextWrapped"] = true;
LMG2L["TextLabel_b"]["BorderSizePixel"] = 0;
LMG2L["TextLabel_b"]["TextScaled"] = true;
LMG2L["TextLabel_b"]["BackgroundColor3"] = Color3.fromRGB(120, 0, 0);
LMG2L["TextLabel_b"]["Size"] = UDim2.new(0.61062, 0, 0.07826, 0);
LMG2L["TextLabel_b"]["Text"] = [[project primo]];
LMG2L["TextLabel_b"]["Position"] = UDim2.new(0.03097, 0, 0.05217, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.r6
LMG2L["r6_c"] = Instance.new("TextButton", LMG2L["executor_6"]);
LMG2L["r6_c"]["BorderSizePixel"] = 0;
LMG2L["r6_c"]["BackgroundColor3"] = Color3.fromRGB(163, 0, 0);
LMG2L["r6_c"]["Size"] = UDim2.new(0.05628, 0, 0.11215, 0);
LMG2L["r6_c"]["BorderColor3"] = Color3.fromRGB(8, 29, 5);
LMG2L["r6_c"]["Text"] = [[r6]];
LMG2L["r6_c"]["Name"] = [[r6]];
LMG2L["r6_c"]["Position"] = UDim2.new(0.5545, 0, 0.82674, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.r6.LocalScript
LMG2L["LocalScript_d"] = Instance.new("LocalScript", LMG2L["r6_c"]);



-- Players.paulotnl3.PlayerGui.ScreenGui.executor.TextLabel2
LMG2L["TextLabel2_e"] = Instance.new("TextLabel", LMG2L["executor_6"]);
LMG2L["TextLabel2_e"]["BorderSizePixel"] = 0;
LMG2L["TextLabel2_e"]["BackgroundColor3"] = Color3.fromRGB(140, 0, 0);
LMG2L["TextLabel2_e"]["Size"] = UDim2.new(0.29437, 0, 0.07477, 0);
LMG2L["TextLabel2_e"]["Text"] = [[r6 "It's not working yet"]];
LMG2L["TextLabel2_e"]["Name"] = [[TextLabel2]];
LMG2L["TextLabel2_e"]["Position"] = UDim2.new(0.65801, 0, 0.04673, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.apagar
LMG2L["apagar_f"] = Instance.new("TextButton", LMG2L["executor_6"]);
LMG2L["apagar_f"]["BorderSizePixel"] = 0;
LMG2L["apagar_f"]["BackgroundColor3"] = Color3.fromRGB(163, 0, 0);
LMG2L["apagar_f"]["Size"] = UDim2.new(0.15487, 0, 0.14783, 0);
LMG2L["apagar_f"]["BorderColor3"] = Color3.fromRGB(8, 29, 5);
LMG2L["apagar_f"]["Text"] = [[clear]];
LMG2L["apagar_f"]["Name"] = [[apagar]];
LMG2L["apagar_f"]["Position"] = UDim2.new(0.36726, 0, 0.81739, 0);


-- Players.paulotnl3.PlayerGui.ScreenGui.executor.UIDragDetector
LMG2L["UIDragDetector_10"] = Instance.new("UIDragDetector", LMG2L["executor_6"]);



-- Players.paulotnl3.PlayerGui.ScreenGui.executor.UIAspectRatioConstraint
LMG2L["UIAspectRatioConstraint_11"] = Instance.new("UIAspectRatioConstraint", LMG2L["executor_6"]);
LMG2L["UIAspectRatioConstraint_11"]["AspectRatio"] = 2.15888;


-- Players.paulotnl3.PlayerGui.ScreenGui.😈.LocalScript
local function C_3()
	local script = LMG2L["LocalScript_3"];
	local botao = script.Parent -- Botão 😈	
	local executor = botao.Parent:WaitForChild("executor") -- Sua GUI	
	
	botao.MouseButton1Click:Connect(function()	
	    executor.Visible = not executor.Visible	
	end)	
end;
task.spawn(C_3);
-- Players.paulotnl3.PlayerGui.ScreenGui.LocalScript
local function C_5()
	local script = LMG2L["LocalScript_5"];
	local gui = script.Parent	
	
	local botaoApagar = gui:FindFirstChild("apagar", true)	
	local caixaScript = gui:FindFirstChild("script", true)	
	
	botaoApagar.MouseButton1Click:Connect(function()	
	    caixaScript.Text = ""	
	end)	
end;
task.spawn(C_5);
-- Players.paulotnl3.PlayerGui.ScreenGui.executor.📎.LocalScript
local function C_8()
	local script = LMG2L["LocalScript_8"];
	-- Substitua pelo ID do seu badge:	
	local BADGE_ID = 0000000000 -- coloque aqui o ID do seu badge	
	
	local Players = game:GetService("Players")	
	local BadgeService = game:GetService("BadgeService")	
	
	local player = Players.LocalPlayer	
	local button = script.Parent  -- o botão 📎	
	
	button.MouseButton1Click:Connect(function()	
	    	
	    -- Tenta conceder o badge	
	    local success, message = pcall(function()	
	        if not BadgeService:UserHasBadgeAsync(player.UserId, BADGE_ID) then	
	            BadgeService:AwardBadge(player.UserId, BADGE_ID)	
	            print("Conquista 'executor 📎' concedida!")	
	        else	
	            print("O jogador já tem esse badge.")	
	        end	
	    end)	
	
	    if not success then	
	        warn("Erro ao dar o badge: ".. tostring(message))	
	    end	
	end)	
end;
task.spawn(C_8);
-- Players.paulotnl3.PlayerGui.ScreenGui.executor.r6.LocalScript
local function C_d()
	local script = LMG2L["LocalScript_d"];
	local botao = script.Parent	
	
	botao.MouseButton1Click:Connect(function()	
	    local player = game.Players.LocalPlayer	
	    local char = player.Character or player.CharacterAdded:Wait()	
	    local humanoid = char:WaitForChild("Humanoid")	
	
	    -- Para animações atuais	
	    humanoid:StopAnimations()	
	
	    -- Função para carregar animação	
	    local function playAnim(id)	
	        local anim = Instance.new("Animation")	
	        anim.AnimationId = "rbxassetid://" .. id	
	        local track = humanoid:LoadAnimation(anim)	
	        return track	
	    end	
	
	    -- Animações R6	
	    local idle1  = playAnim(180435571)	
	    local idle2  = playAnim(180435792)	
	    local walk   = playAnim(180426354)	
	    local run    = playAnim(180426354)	
	    local jump   = playAnim(125750702)	
	    local fall   = playAnim(180436148)	
	    local climb  = playAnim(180436334)	
	
	    -- Idle padrão tocando sempre	
	    idle1:Play()	
	
	    humanoid.StateChanged:Connect(function(old, new)	
	        if new == Enum.HumanoidStateType.Running then	
	            walk:Play()	
	        elseif new == Enum.HumanoidStateType.RunningNoPhysics then	
	            run:Play()	
	        elseif new == Enum.HumanoidStateType.Jumping then	
	            jump:Play()	
	        elseif new == Enum.HumanoidStateType.Freefall then	
	            fall:Play()	
	        elseif new == Enum.HumanoidStateType.Climbing then	
	            climb:Play()	
	        end	
	    end)	
	
	    print("Animações R6 ativadas!")	
	end)	
end;
task.spawn(C_d);

return LMG2L["ScreenGui_1"], require;

