    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
    {
        List<NLPNode> list = new ArrayList<>();

        list.addAll(nodes[predicateID].getSubNodeList());
        list.remove(nodes[predicateID]);
       
        for (NLPNode node : nodes[predicateID].getAncestorSet()) 
            for (NLPNode dependent : node.getDependentList())
                if (dependent.compareTo(nodes[predicateID]) != 0)  list.add(dependent);

        return list;
    }
