🏠 Home Directory Safe Mover & Backup Utility

This Python script provides a robust and secure way to move files from common user directories (like ~/Documents, ~/Pictures) and the home directory root (~) to an external backup device. It is designed to maximize safety against accidental data loss and drive space issues.

✨ Key FeaturesAtomic Move Logic: Files are moved using a Copy $\rightarrow$ Verify $\rightarrow$ Delete pattern, ensuring the source file is only deleted after a complete and verified copy exists on the destination.
Integrity Check (SHA256): Verification uses both file size and a SHA256 checksum to guarantee the data written to the backup destination is identical to the source.
Critical Safety Lock: Performs a filesystem check using device IDs (os.stat().st_dev). The script will abort if the source and target are on the same physical disk/filesystem, preventing the unintentional loss of files if the external drive is unmounted.
Categorized Processing: Targets common home directory subfolders (e.g., Pictures, Videos) and moves their contents to corresponding folders on the backup drive.Stray File Capture:

Looks for common document/media extensions 

(.pdf, .jpg, .txt, etc.) directly in the home directory (/home/carlos) and moves them to an Other_Stray_Files folder.
Detailed Logging: Logs all operations, warnings, and errors to a unique, timestamped log file.

Audio Feedback: Plays customizable .wav files for start, success, and error notifications.

⚙️ Configuration & ExecutionDefault PathsThe script is configured by default to target common Linux user directories:VariableDefault ValueDescriptionDEFAULT_SOURCE_DIR/home/carlosThe user's home directory. The script processes its subfolders

(e.g., ~/Pictures).DEFAULT_TARGET_BASE_DIR/run/media/carlos/nvme/MediaThe base mounting point for the external backup drive.DEFAULT_CATEGORIESPictures, Documents, Videos, MusicSubfolders within the source directory to be processed.STRAY_CATEGORYOther_Stray_FilesDestination for files found directly in the home directory.

Command-Line UsageThe script supports overriding the default paths and configuring logging/sounds via command-line arguments.Bash# Run with default settings (INFO logging):
./backup_script_name.py

# Run with custom paths and DEBUG logging (for verbose troubleshooting):
./backup_script_name.py -s /home/carlos/Test -t /mnt/ExternalBackup -v

# Run with custom sound notifications:
./backup_script_name.py \
    --sound-start /path/to/my/custom/start.wav \
    --sound-success /path/to/my/custom/success.wav
LoggingA unique log file is generated for every execution in the source directory (/home/carlos by default), using a timestamp for identification:[2025-10-18 15:39:25] INFO: Moving file.txt (1234 bytes)

[2025-10-18 15:39:25] INFO: SUCCESS: Moved and verified file.txt
/home/carlos/backup_log_YYYYMMDD_HHMMSS.log

⚠️ Safety Warning: Filesystem CheckThe most critical feature is the filesystem check. If the script detects that your Source directory and your Target Base Directory are on the same storage device, it will immediately stop and log a critical error.
Why this is essential: If your external backup drive (/run/media/carlos/nvme/Media) is unmounted, its path becomes a local empty directory. If the script were to run, it would move files from ~/Documents to the local, unmounted /run/media/carlos/nvme/Media/Documents, effectively moving files from one place on your main hard drive to another, which risks filling up your main hard drive and potentially causing confusion/data loss.
Always ensure your target backup drive is mounted before running the script.

📂 RestorationSince this script moves files (deleting the original upon successful verification), restoration is a simple manual process:Navigate to your backup location (e.g., /run/media/carlos/nvme/Media/Pictures).
Copy the desired file back to the corresponding location on your home directory (e.g., ~/Pictures).Because the original is deleted after a safe transfer, there is no versioning needed for the moved files—the files on the external drive are your active backup.
