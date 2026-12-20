Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 |
  Select-Object TimeCreated, @{N='User';E={$_.Properties[0].Value}}, @{N='CallerComputer';E={$_.Properties[1].Value}} |
  Format-Table -AutoSize
