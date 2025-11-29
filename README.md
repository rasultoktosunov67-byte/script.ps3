# script.ps3
Add-Type -AssemblyName System.Windows.Forms
Start-Sleep -Milliseconds 200
[System.Windows.Forms.SendKeys]::SendWait("{F11}")
Start-Sleep -Milliseconds 300

$skull = @'
          .                                                      .
        .n                   .                 .                  n.
  .   .dP                  dP                   9b                 9b.    .
 4    qXb         .       dX                     Xb       .        dXp     t
dX.    9Xb      .dXb    __                         __    dXb.     dXP     .Xd
9XXb._       _.dXXXXb dXXXXbo.                 .odXXXXb dXXXXb._       _.dXXP
 9XXXXXXXXXXXXXXXXXXXVXXXXXXXXOo.           .oOXXXXXXXXVXXXXXXXXXXXXXXXXXXXP
  `9XXXXXXXXXXXXXXXXXXXXX'~   ~`OOO8b   d8OOO'~   ~`XXXXXXXXXXXXXXXXXXXXXP'
    `9XXXXXXXXXXXP' `9XX'          `98v8P'           `XXP' `9XXXXXXXXXXXP'
        ~~~~~~~~      9X.          .db|db.          .XP      ~~~~~~~~
                      )b.  .dbo.dP'`v'`v'`9b.odb.  .d( 
                    ,dXXXXXXXXXXXb     ) (     dXXXXXXXXXXXb.
                   dXXXXXXXXXXXP'      `v'      `9XXXXXXXXXXXb
                  dXXXXXXXXXXXP                    9XXXXXXXXXXXb
                 dXXXXXXXXXXXXb                    dXXXXXXXXXXXXb
                 9XXb'   `XXXXXb                  dXXXXX'   `dXXP
                  `'       `XXXXb                dXXXX'       `'
                            `XXXXXb            dXXXXX'
                              `XXXXXb        dXXXXX'
                                `XXXXb.    .dXXXX'
                                  `XXXXXXXXXXX'
                                    `XXXXXXX'
'@

$chars = "@#%&$+=-<>/\|█▓▒░"

function Glitch-Line {
    param($length)
    $line = ""
    for ($i=0; $i -lt $length; $i++) {
        $line += $chars[(Get-Random -Minimum 0 -Maximum $chars.Length)]
    }
    return $line
}

function Get-WindowSize {
    $width = $Host.UI.RawUI.WindowSize.Width
    $height = $Host.UI.RawUI.WindowSize.Height
    return @{Width=$width; Height=$height}
}

function Glitch-Skull {
    param($skull, $width)
    $lines = $skull -split "`n"
    foreach ($line in $lines) {
        $roll = Get-Random -Minimum 1 -Maximum 8
        $lineToPrint = $line.PadRight([Math]::Min($width, $line.Length))
        switch ($roll) {
            1 { Write-Host (Glitch-Line $width) -ForegroundColor White }
            2 { 
                $half = $line.Substring(0, [Math]::Floor($line.Length/2))
                Write-Host (($half) + (Glitch-Line ($width - $half.Length))) -ForegroundColor DarkRed
            }
            3 { 
                $shift = " " * (Get-Random -Minimum 0 -Maximum 10)
                Write-Host ($shift + $lineToPrint) -ForegroundColor DarkRed
            }
            4 { 
                $vert = Get-Random -Minimum 0 -Maximum 3
                Write-Host (($lineToPrint.Substring(0, [Math]::Min($lineToPrint.Length, $vert))) + (Glitch-Line ($width - $vert))) -ForegroundColor Red
            }
            default { Write-Host $lineToPrint -ForegroundColor DarkRed }
        }
        Start-Sleep -Milliseconds (Get-Random -Minimum 8 -Maximum 18)
    }
}

function Aggressive-Phrases {
    param($width)
    $phrases = @(
        "OVERLOAD SEQUENCE",
        "STRUCTURE COLLAPSE",
        "CHANNEL SATURATION",
        "UNSTABLE FEEDBACK",
        "PEAK OUTPUT BREACH",
        "DATA NOISE RISING",
        "PRESSURE MAXIMUM",
        "SIGNAL FRACTURE"
    )
    for ($i=0; $i -lt 8; $i++) {
        Write-Host ("[!] " + $phrases[(Get-Random 0 $phrases.Count)]).PadRight($width) -ForegroundColor White
        Write-Host (Glitch-Line $width) -ForegroundColor Red
        Start-Sleep -Milliseconds 35
    }
}

function Glitch-Block {
    param($lines, $width)
    for ($i=0; $i -lt $lines; $i++) {
        Write-Host (Glitch-Line $width) -ForegroundColor Red
        Start-Sleep -Milliseconds 20
    }
}

function Chaos-Wall {
    param($width, $height)
    for ($i=0; $i -lt [Math]::Floor($height / 2); $i++) {
        Write-Host (Glitch-Line $width) -ForegroundColor DarkRed
    }
}

Clear-Host
Write-Host "INITIALIZING MAXIMUM FULLSCREEN CHAOS..." -ForegroundColor Red
Start-Sleep -Milliseconds 300
Clear-Host

while ($true) {
    $size = Get-WindowSize
    $width = $size.Width
    $height = $size.Height

    Glitch-Block -lines ([Math]::Floor($height/10)) -width $width

    Clear-Host
    Glitch-Skull -skull $skull -width $width

    Aggressive-Phrases -width $width

    Chaos-Wall -width $width -height $height

    for ($i=0; $i -lt 15; $i++) {
        Write-Host (Glitch-Line $width) -ForegroundColor Red
        Start-Sleep -Milliseconds 15
    }

    Start-Sleep -Milliseconds 100
    Clear-Host
}
