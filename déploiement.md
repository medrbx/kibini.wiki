[Starman](https://metacpan.org/pod/distribution/Starman/script/starman) est un serveur web PSGI.  
Il suffit d'installer le paquet debian starman.

[Ubic-Service-Plack](https://metacpan.org/pod/Ubic::Service::Plack) permet de faire fonctionner un serveur PSGI (ici via Starman) en tant que service (daemon).  
On installe le module perl Ubic::Service::Plack.  
On crée ensuite un fichier de configuration /etc/ubic/service/kibini_prod :

	#! /usr/bin/perl

	use Ubic::Service::Plack;

	my $dir = "/home/kibini/kibini_prod";
	
	return Ubic::Service::Plack->new({
			server => "Starman",
			app      => "$dir/dancer/bin/app.psgi",
			port     => 1789,
			ubic_log => "$dir/log/ubic.log",
			stdout   => "$dir/log/stdout.log",
			stderr   => "$dir/log/stderr.log",
			user     => "kibini"
	});

On lance le service :

	$ sudo ubic start kibini_prod

À chaque modification sur les fichiers du repértoire dancer/lib, il est nécessaire de redémarrer le service :

	$ sudo ubic restart kibini_prod