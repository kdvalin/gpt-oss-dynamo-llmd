up:
	helmfile apply -n kvalin
	oc apply -f httproute.yaml

down:
	oc delete -f httproute.yaml
	helmfile destroy -n kvalin
