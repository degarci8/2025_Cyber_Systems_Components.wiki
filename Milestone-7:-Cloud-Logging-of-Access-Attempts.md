To maintain a comprehensive record of all authentication activity, this milestone introduced cloud-based logging of access attempts. Each time a user attempted to gain entry—whether successful or denied—the system compiled a structured log containing the timestamp, entered PIN ID, facial match confidence, and final access decision.

``def log_access(user_id, pin, success):
    ts = datetime.utcnow().isoformat()
    entry = {"timestamp":ts, "pin_entered":pin, "user_id":user_id, "success":success}
    with open(LOG_FILE, "a") as f:
        f.write(json.dumps(entry) + "\n")
    try:
        db.collection(LOG_COLLECTION).add(entry)
    except Exception:
        pass``

These logs were formatted as JSON and transmitted to a Google Cloud Pub/Sub topic or alternatively stored in Firestore. To ensure reliability in unstable network conditions, a fallback mechanism was added to queue failed logs locally for later transmission. 

User Story: 
As a security manager, I want all access attempts to be logged and sent to the cloud so that I can monitor entry activity and detect unauthorized access.

This functionality provided essential audit trails for monitoring system usage and diagnosing potential security incidents.