cnifs (root): restart the db with

    /usr/local/etc/rc.d/postgresql restart

cni (root): restart the web server with 

    service apache2 restart

cni (nims): restart the processes in the tmux session (e.g., `tmux attach`, ...)

    PYTHONPATH=. nimsproc/sorter.py -l debug -p /scratch/cni/unsortable postgresql://nims:nims@cnifs.stanford.edu:5432/nims /scratch/cni/upload /cnifs/nims
    PYTHONPATH=. nimsproc/scheduler.py postgresql://nims:nims@cnifs.stanford.edu:5432/nims /cnifs/nims
    PYTHONPATH=. nimsproc/sorter.py -p /scratch/lucas/unsortable
    postgresql://nims:nims@cnifs.stanford.edu:5432/lucas /scratch/lucas/upload/ /cnifs/nims/lucas-nims/
    PYTHONPATH=. nimsproc/scheduler.py postgresql://nims:nims@cnifs.stanford.edu:5432/lucas /cnifs/nims/lucas-nims/
    PYTHONPATH=. nimsproc/processor.py -j4 -t /scratch/lucas/tmp -e "~Epoch.psd.contains(u'mux')" postgresql://nims:nims@cnifs.stanford.edu:5432/lucas /cnifs/nims/lucas-nims /cnifs/nims/lucas-physio

reaper (nims): restart the processes in the tmux session (e.g., `tmux attach`, ...)

predator (nims): restart the processes in the tmux session (e.g., `tmux attach`, ...)

predator (root): stop nfs with

    service nfs-kernel-server stop

predator (nims): unmount and remount nimsfs with

     fusermount -u /nimsfs
     fusermount -u /nimsfs_god
     . ~/tg2env/bin/activate
     ./nimsutil/nimsfs.py -rg /net/cnifs/cnifs/nims/ /nimsfs_god
     ./nimsutil/nimsfs.py -r /net/cnifs/cnifs/nims/ /nimsfs

predator (root): start nfs with
    service nfs-kernel-server start

Note: if you have trouble unmounting nimsfs, try 'umount -l /nimsfs'.