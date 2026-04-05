# Full-leve
local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Button = Instance.new("TextButton")

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Frame.Size = UDim2.new(0, 200, 0, 150)
Frame.Position = UDim2.new(0.1, 0, 0.3, 0)

Button.Parent = Frame
Button.Size = UDim2.new(0, 180, 0, 40)
Button.Position = UDim2.new(0.05, 0, 0.2, 0)
Button.Text = "Ativar"

Button.MouseButton1Click:Connect(function()
    print("Botão clicado!")
end)
