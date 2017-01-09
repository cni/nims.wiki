cni (root): restart the db with

    /usr/local/etc/rc.d/postgresql restart

cni (root): restart the web server with 

    service apache2 restart

cni (nims): restart the processes in the tmux session (e.g., `tmux attach`, ...)

    PYTHONPATH=. nimsproc/sorter.py -l debug -p /scratch/cni/unsortable postgresql://nims:nims@cni.stanford.edu:5432/nims /scratch/cni/upload /nimsfs/nims
    PYTHONPATH=. nimsproc/scheduler.py postgresql://nims:nims@cni.stanford.edu:5432/nims /nimsfs/nims
    PYTHONPATH=. nimsproc/sorter.py -p /scratch/lucas/unsortable
    postgresql://nims:nims@cni.stanford.edu:5432/lucas /scratch/lucas/upload/ /nimsfs/nims/lucas-nims/
    PYTHONPATH=. nimsproc/scheduler.py postgresql://nims:nims@cni.stanford.edu:5432/lucas /nimsfs/nims/lucas-nims/
    PYTHONPATH=. nimsproc/processor.py -j4 -t /scratch/lucas/tmp -e "~Epoch.psd.contains(u'mux')" postgresql://nims:nims@cni.stanford.edu:5432/lucas /nimsfs/nims/lucas-nims /nimsfs/nims/lucas-physio

reaper (nims): restart the processes in the tmux session (e.g., `tmux attach`, ...)

predator (nims): restart the processes in the tmux session (e.g., `tmux attach`, ...)

reaper (root): stop nfs with

    service nfs-kernel-server stop

reaper (nims): unmount and remount nimsfs with

     fusermount -u /nimsfs
     fusermount -u /nimsfs_god
     . ~/tg2env/bin/activate
     ./nimsutil/nimsfs.py -rg /net/nimsfs/mnt/nimsfs/nims/ /nimsfs_god
     ./nimsutil/nimsfs.py -r /net/nimsfs/mnt/nimsfs/nims/ /nimsfs

reaper (root): start nfs with
    service nfs-kernel-server start

Note: if you have trouble unmounting nimsfs, try 'umount -l /nimsfs'.