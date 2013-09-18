A small example script to read mails via IMAP/POP:

	App::uses('ImapLib', 'Tools.Lib');

	$Imap = new ImapLib();
	$Imap->set(ImapLib::S_SERVICE, 'imap'); // for IMAP instead of POP
	$Imap->set(ImapLib::S_NORSH, true);
	
	$res = $Imap->connect($account['address'], $account['password'], $account['host']);
	if (!$res) {
		throw new InternalErrorException('Error connecting: '.$account['address'].' - '.$account['host'].' ('.$account['password'].')');
	}
	$count = $Imap->msgCount();
	$messages = $Imap->msgList();
	if ($delete) {
		$messageNumbers = Set::extract('/Msgno', $messages);
		$res = $Imap->delete($messageNumbers, true);
	}
	$Imap->close();