THE LITTLE PRINCE
Beyond the Six Planets

Chapters X through XV  |  Complete Windows source edition

ALREADY HAVE THE GAME IN VS CODE?

Close the game. If you edited any source or level files, back them up first.
Open the folder containing your existing .venv in VS Code. Copy the new
game ZIP into that folder. In Terminal > New Terminal, use PowerShell.

   Expand-Archive -LiteralPath .\LittlePrince-Chapters-X-XV.zip -DestinationPath . -Force
   .\.venv\Scripts\python.exe main.py

The ZIP contains main.py, the game code, all six planets and the dialogue.
It replaces files with matching names. It excludes .venv and saves\save.json.
On Continue, older checkpoints move to the corrected marker on that planet.
Skip first-time setup if you already installed Pygame here.


HOW TO PLAY ON A NEW WINDOWS PC

Use a 64-bit Windows PC (Intel or AMD) with a keyboard and an internet
connection for the first setup. This guide uses Python 3.12 and Pygame
2.6.1. VS Code is optional. Keep Smart App Control enabled.


FIRST TIME ON THIS PC

1. Extract the game.

   Right-click the game ZIP, choose Extract All, then choose a new folder
   in Documents. Open the extracted folder that contains main.py, src,
   levels and data. Keep these files and folders together.

   Open PowerShell here by clicking the File Explorer address bar, typing
   powershell and pressing Enter. In VS Code, you can instead choose
   File > Open Folder, select this same folder, then Terminal > New Terminal.

2. Check for Python.

   Copy only the command below, paste it into the terminal and press Enter.

   py -3.12 --version

   If it prints Python 3.12 followed by a version number, go to step 3.
   If Windows cannot find py or Python 3.12, run this command.

   winget install --exact --id Python.Python.3.12 --source winget

   After installation, close PowerShell and all VS Code windows. Reopen
   the game folder and start a fresh terminal as in step 1. Check the
   version again. If the command still fails, see HELP below.

3. Set up the game.

   Run each line separately. Wait for the prompt to return before entering
   the next line. The first command creates a local folder called .venv.
   It can finish without printing anything. The second installs Pygame.

   py -3.12 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install pygame==2.6.1

   When Pygame finishes installing, start the game.

   .\.venv\Scripts\python.exe main.py

4. Choose New Game to start in World 1, The King's Kingdom.

   Use the arrow keys and Enter or click a menu item. Choose Continue to
   load your own saved progress. A fresh installation has no saved game.


PLANET SELECTION

Choose Planet Selection on the main menu. All six planets are available.
Click a planet to play it, use the arrow keys and Enter, or press 1 to 6.
The ability named on each planet is its reward for beating the final boss.

   1   X      The King's Kingdom            The King
   2   XI     The Mirror Kingdom            The Swank
   3   XII    The Forgotten Planet          The Drinker
   4   XIII   The Star Empire               The Businessman
   5   XIV    The Lamplighter's World       The Lamp-lighter
   6   XV     The Geographer's Archive      The Geographer

Press E beside each resident to hear the conversation. Pick up memory
fragments for an extra detail. The last portal ends with the Geographer's
advice and the Prince thinking of his flower. The chapter guide in this
folder lists the source pages. AUDIO-CREDITS.txt lists the audio sources.

During play, press Esc to pause, then press P or click Planets. Select a
planet to start at its entrance with your earned abilities and inventory.
Press Esc or click Back to cancel and keep your current position.
Switching planets does not save. To keep your checkpoint, press C while
paused before switching. Later manual saves and world exits still use
the game's single save slot.

Select Credits from the main menu to view the team and work distribution.
Click Back or press Esc or Enter to return to the main menu.


PLAY AGAIN

Open PowerShell in the folder containing main.py and run this one line.

   .\.venv\Scripts\python.exe main.py

You can play offline after setup. Leave the terminal open while playing.

To use the Run button in VS Code, install the Python extension by Microsoft.
Open main.py, press Ctrl+Shift+P and choose Python: Select Interpreter.
Choose the project's .venv. If it is missing, choose Enter interpreter path
and browse to .venv\Scripts\python.exe inside the game folder. Click the
Run Python File button at the top right of the editor.


CONTROLS

   A / D           Move left / right
   Space           Jump, double jump or wall jump
   Shift           Dash
   Q               Use the active special ability once unlocked
   Tab             Switch between unlocked special abilities
   J / K           Sword attack / heavy attack
   L / H           Shoot a star / heal
   E               Talk to a nearby character
   E, Space, Enter Advance dialogue
   V               Toggle spoken dialogue on Windows
   Esc             Pause or resume
   C               Save while paused
   P               Open Planet Selection while paused
   X               Exit Game while paused, or click the red Exit Game button
   T               Open or close the skill tree while paused
   R               Respawn after Game Over or restart while paused


CHECKPOINTS AND FALLS

Touch a beacon until its orb turns blue. Each planet has three beacons.
A fall returns you to your current beacon, or to the entrance if you have
not reached one yet. If you were holding A or D, release it and press again.
After a return, you are protected until you move or use an action.

If you run out of health, press R on Game Over to retry at the beacon.
Pressing R on the pause screen restarts the whole planet. To resume after
quitting, save with Esc then C before you exit.

On planets 3 and 6, jump straight up and press Space again near the top
of your jump to land on the step above the last beacon. Jump right from
there to clear the wall. On planet 5, defeat the Eclipse Guardian to open
the light barrier, then jump across to the final arena.


RETREAT IN WORLD 2

After defeating The Reflection, the first tall gate disappears. During
the Mirror Monarch fight, move to the left side of the arena, between
the spikes and the short pillar. Hold A and press Space to jump. Near
the top of the jump, release Space and press it again. Hold A to land on
the ledge behind the pillar. The boss fight stays active.


SAVE OR MOVE YOUR PROGRESS

Press Esc, then C to save your checkpoint. Wait for "Checkpoint saved."
Press Esc to resume, or press X to quit. Exiting does not save progress.
The game also saves when you use a world exit after defeating its boss.

There is one save slot. Each save replaces saves\save.json. To keep a
second copy, close the game and copy that file somewhere safe.

To move to another PC, extract the original game ZIP and repeat setup.
Close the game on both PCs. Back up any save you want to keep on the new
PC, then copy the old saves\save.json into the new saves folder. Choose
Continue. Create a fresh .venv on each PC.


HELP

"winget" is not recognized
   Download the Windows installer (64-bit) from the official Python page.
   https://www.python.org/downloads/release/python-31210/
   Select Add python.exe to PATH and keep the Python launcher selected.
   Choose Install Now. Restart your terminal or VS Code and retry step 2.

"Python was not found" or "py" is not recognized after installation
   In a fresh terminal, try both py -3.12 --version and python --version.
   If only python reports 3.12, use the following line in place of the
   first command in step 3, then install Pygame as shown there.

   python -m venv .venv

   If neither works, check Settings > Apps > Installed apps for Python 3.12.
   Use the installer above to add the launcher and Python to PATH.

"Can't open file" or main.py is missing
   Run the command below. If it prints False, repeat step 1 in the folder
   where you can see main.py. Check that the ZIP has been extracted.

   Test-Path .\main.py

"No module named pygame"
   Run the Pygame install command in step 3 again. Launch with the exact
   command under PLAY AGAIN so both commands use the same Python.

PowerShell reports that Activate.ps1 cannot run
   These commands work without activation. Use the full command under
   PLAY AGAIN. You can leave the PowerShell execution policy unchanged.

Windows blocks a file
   This guide does not require Play.cmd. If Windows blocks Python, Pygame
   or another game file, stop and check the file name and warning in
   Windows Security. Leave security protections on. If you need help,
   share the blocked file name and the exact error message.
