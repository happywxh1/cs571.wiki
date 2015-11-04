    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID) {
        // TODO: return argument candidates using the higher-order pruning.
        List<NLPNode> list = new ArrayList<>();
        NLPNode pred = nodes[predicateID], prev;
		
        while(pred!=null){
            // get the descendents
            for (NLPNode node : pred.getDependentList()){
                if (node != prev) list.add(node);
            }
            //move to the head; find the head's descendents
            prev=pred;
            pred=pred.getHead();
        }
		
        return list;
    }