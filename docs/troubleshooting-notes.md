# Troubleshooting & Break-Fix Notes

## 1. Windows 11 DNS Misconfiguration (Domain & GPO Failure)
- **Symptom:** Domain authentication delays / GPO updates fail on the Windows 11 client.
- **Checks:** Ran `ipconfig /all` and `nslookup Kdomain.local`; checked DNS server entry on the NIC.
- **Root Cause:** Client DNS pointed to an external/unreachable resolver instead of the AD-integrated DNS server.
- **Fix:** Updated IPv4 DNS to the Windows Server DC IP.
- **Verification:** Confirmed `nslookup` resolves DC/SRVs, ran `gpupdate /force`, and checked `gpresult /r`.

## 2. Shared Folder Access Denied
- **Symptom:** User receives Access Denied opening a departmental network share.
- **Checks:** Reviewed both Share permissions and NTFS Security tab + Effective Access.
- **Root Cause:** Restrictive Share/NTFS permission or missing RBAC group membership.
- **Fix:** Aligned group permissions (least privilege) and re-tested from the client.
- **Verification:** Confirmed read/write works for authorized users and remains blocked for others.
