local p=game.Players.LocalPlayer
local UIS=game:GetService("UserInputService")

-- GUI
local g=Instance.new("ScreenGui",p.PlayerGui)
g.ResetOnSpawn=false

-- Bolinha flutuante
local ball=Instance.new("TextButton",g)
ball.Size=UDim2.new(0,55,0,55)
ball.Position=UDim2.new(0,15,0.6,0)
ball.Text="⚡"
ball.BackgroundColor3=Color3.fromRGB(140,0,200)
ball.TextColor3=Color3.new(1,1,1)
ball.Font=Enum.Font.GothamBold
ball.TextSize=24
ball.BorderSizePixel=0
ball.AutoButtonColor=true
ball.AnchorPoint=Vector2.new(0,0)
ball.ClipsDescendants=true
ball.Name="OpenBall"
ball.Parent=g
ball.BackgroundTransparency=0
ball.ZIndex=10
ball.CornerRadius=UDim.new(1,0)
Instance.new("UICorner",ball)

-- Menu principal
local x=Instance.new("Frame",g)
x.Size=UDim2.new(0,300,0,280)
x.Position=UDim2.new(0.5,-150,0.5,-140)
x.BackgroundColor3=Color3.fromRGB(18,18,18)
x.BorderColor3=Color3.fromRGB(160,0,255)
x.BorderSizePixel=2
x.Visible=false

-- Título
local t=Instance.new("TextLabel",x)
t.Size=UDim2.new(1,0,0,35)
t.Text="⚡ MENU ⚡"
t.BackgroundColor3=Color3.fromRGB(25,25,25)
t.TextColor3=Color3.fromRGB(180,0,255)
t.Font=Enum.Font.GothamBold
t.TextSize=18

-- Minimizar
local min=Instance.new("TextButton",x)
min.Size=UDim2.new(0,30,0,30)
min.Position=UDim2.new(1,-35,0,2)
min.Text="-"
min.BackgroundColor3=Color3.fromRGB(40,40,40)
min.TextColor3=Color3.new(1,1,1)
min.Font=Enum.Font.GothamBold
min.TextSize=20

-- Criar botões
local function btn(txt,y)
	local b=Instance.new("TextButton",x)
	b.Size=UDim2.new(0,260,0,40)
	b.Position=UDim2.new(0,20,0,y)
	b.Text=txt
	b.BackgroundColor3=Color3.fromRGB(60,0,0)
	b.TextColor3=Color3.new(1,1,1)
	b.Font=Enum.Font.GothamBold
	b.TextSize=16
	return b
end

local gB=btn("IMORTAL: OFF",60)
local sB=btn("SPEED: OFF",115)
local dB=btn("DUPLICAR ITEM",170)
dB.BackgroundColor3=Color3.fromRGB(40,40,40)

-- Abrir/fechar menu
ball.MouseButton1Click:Connect(function()
	x.Visible=not x.Visible
end)

-- Arrastar bolinha
do
	local drag=false
	local start,pos
	ball.InputBegan:Connect(function(i)
		if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
			drag=true
			start=i.Position
			pos=ball.Position
		end
	end)
	ball.InputEnded:Connect(function() drag=false end)
	UIS.InputChanged:Connect(function(i)
		if drag and (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement) then
			local d=i.Position-start
			ball.Position=UDim2.new(pos.X.Scale,pos.X.Offset+d.X,pos.Y.Scale,pos.Y.Offset+d.Y)
		end
	end)
end

-- Arrastar menu
do
	local drag=false
	local start,pos
	t.InputBegan:Connect(function(i)
		if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
			drag=true start=i.Position pos=x.Position
		end
	end)
	t.InputEnded:Connect(function() drag=false end)
	UIS.InputChanged:Connect(function(i)
		if drag and (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement) then
			local d=i.Position-start
			x.Position=UDim2.new(pos.X.Scale,pos.X.Offset+d.X,pos.Y.Scale,pos.Y.Offset+d.Y)
		end
	end)
end

-- Funções
local G,S=false,false
local hc
local ns,fs=16,50

local function char()
	return p.Character or p.CharacterAdded:Wait()
end
local function hum()
	return char():WaitForChild("Humanoid")
end

-- Imortal
gB.MouseButton1Click:Connect(function()
	local u=hum()
	G=not G
	if G then
		gB.Text="IMORTAL: ON"
		gB.BackgroundColor3=Color3.fromRGB(120,0,180)
		u.MaxHealth=math.huge
		u.Health=u.MaxHealth
		hc=u.HealthChanged:Connect(function()
			if G then u.Health=u.MaxHealth end
		end)
	else
		gB.Text="IMORTAL: OFF"
		gB.BackgroundColor3=Color3.fromRGB(60,0,0)
		u.MaxHealth=100 u.Health=100
		if hc then hc:Disconnect() end
	end
end)

-- Speed
sB.MouseButton1Click:Connect(function()
	local u=hum()
	S=not S
	if S then
		sB.Text="SPEED: ON"
		sB.BackgroundColor3=Color3.fromRGB(0,140,200)
		u.WalkSpeed=fs
	else
		sB.Text="SPEED: OFF"
		sB.BackgroundColor3=Color3.fromRGB(60,0,0)
		u.WalkSpeed=ns
	end
end)

-- Duplicar item
dB.MouseButton1Click:Connect(function()
	local T=char():FindFirstChildOfClass("Tool")
	if T then
		T:Clone().Parent=p.Backpack
		dB.Text="DUPLICADO ✔"
	else
		dB.Text="SEM ITEM ❌"
	end
	task.delay(.8,function() dB.Text="DUPLICAR ITEM" end)
end)

-- Minimizar
local fechado=false
local tam=x.Size
min.MouseButton1Click:Connect(function()
	fechado=not fechado
	if fechado then
		min.Text="+"
		for _,v in pairs(x:GetChildren()) do
			if v:IsA("TextButton") and v~=min then v.Visible=false end
		end
		x.Size=UDim2.new(tam.X.Scale,tam.X.Offset,0,35)
	else
		min.Text="-"
		for _,v in pairs(x:GetChildren()) do
			if v:IsA("TextButton") then v.Visible=true end
		end
		x.Size=tam
	end
end)

-- Reaplica ao morrer
p.CharacterAdded:Connect(function()
	task.wait(.5)
	local u=hum()
	if G then u.MaxHealth=math.huge u.Health=u.MaxHealth end
	if S then u.WalkSpeed=fs end
end)
